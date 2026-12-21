---
name: dependabot-alerts
description: Fix the open Dependabot security alerts of the eventcally-ical-importer repo by hand: read and group the alerts, bump each affected package (uv.lock, frontend/ npm lock, Docker images, Actions) to its patched version while keeping the repo's lockstep pins in step, verify locally, then open a PR and watch it with /pr. Use it whenever the user mentions Dependabot alerts or findings, security alerts, vulnerable dependencies, CVEs/GHSAs in dependencies, "update dependabot findings", "fix the security alerts", or asks to bump a package because of a vulnerability, even if they do not name Dependabot. Not for routine minor/patch version updates without an alert.
---

# Fix Dependabot security alerts

Dependabot in this repo opens **no PRs** (every ecosystem in `.github/dependabot.yml` has
`open-pull-requests-limit: 0` and security updates are off), but the alerts stay on. So the
fixes are done by hand, and this skill is that hand. The goal: every open alert that has a
patched version is fixed in one PR, only alerted packages move (each to the newest version
within its current major, as Dependabot itself would do), and every lockstep pin that
Dependabot would have missed moves with it.

The scope is **security alerts only**. Do not slip in unrelated version updates: a security
PR should be small so it is easy to review and safe to merge fast.

## 1. Read the alerts

```bash
python3 .claude/skills/dependabot-alerts/scripts/list_alerts.py          # grouped, readable
python3 .claude/skills/dependabot-alerts/scripts/list_alerts.py --json   # for details
```

The script (stdlib only, needs an authenticated `gh`) folds the many alerts (one per
advisory and manifest) into one row per package and lockfile directory, with the
**highest first-patched version** across its advisories. That version fixes all of them
at once. For details on one advisory: `gh api repos/{owner}/{repo}/dependabot/alerts/<n>`.

If there are no open alerts, say so and stop. If `gh` answers "Dependabot alerts are
disabled for this repository", tell the user: they are switched on under the repo's
Settings → Code security → Dependabot alerts (an admin's call, do not change it yourself).

## 2. Plan each bump

For each row, decide how to reach `>= min_patched`, and sort it into one of three
buckets:

- **Do it.** A patch or minor bump, or a transitive package that its parent's range
  already allows.
- **Ask first.** It needs a **major** bump (of the package or of a direct parent), a
  Python minor, or one of the deliberate holds in `dependabot.yml` / `pyproject.toml`:
  - `tatsu==5.15.1` and `ics==0.7.2`: newer tatsu versions crash the iCal import on
    Python 3.12. A tatsu or ics alert needs a check that the import still works
    (`tests/` parse `tests/goslar-sitzung.ical`), so show the user first.
  - `SQLAlchemy<2.1`: 2.1 defaults `postgresql://` to the psycopg 3 driver.
  - `postgis/postgis` (PostgreSQL major = data migration).
  These are deliberate, multi-file changes. Show the user what breaks and let them
  decide. Fix the rest in the meantime.
- **Cannot fix.** There is no patched version, or the vulnerable code is not reachable
  and the user would rather dismiss it. Never dismiss an alert on your own (dismissing is
  visible on GitHub and hides future reports). List it in the report with a
  recommendation.

Find out how a package gets in before you pick the command:

- Python: `uv tree --invert --package <pkg>`
- npm: `npm ls <pkg> --prefix frontend`

A transitive package that only a dev tool pulls in (e.g. `filelock` via
`pre-commit → virtualenv`) still gets fixed. It is cheap, and it clears the alert.

## 3. Branch

Start from an up-to-date `main` with a clean tree:

```bash
git switch main && git pull && git switch -c issue/security-alerts-$(date +%Y-%m-%d)
```

## 4. Bump, one ecosystem at a time

### Python (`uv.lock`)

Never hand-edit `uv.lock`; CI and Docker run `uv sync --locked`.

- Transitive, or direct with a range that already allows the fix:
  `uv lock --upgrade-package <pkg>` (several `--upgrade-package` flags in one call). It
  takes the newest version the ranges allow, which is usually past `min_patched`; that is
  intended. Check the `Updated … -> …` lines: if one crosses a major, treat it as "ask first".
- Direct with a range that blocks it: raise the lower bound in `pyproject.toml` with
  `uv add '<pkg>>=<version>'`, keeping the existing upper bound style.
- Dev group: its packages are **exact** pins (`==`); keep that style with
  `uv add --dev '<pkg>==<version>'`.
- Then `uv sync` so `.venv` matches.

**Lockstep pins:** black, isort and flake8 are pinned in `pyproject.toml` (dev group)
**and** as hook `rev:` in `.pre-commit-config.yaml`. Dependabot ignores them by name, so
their security fixes only come this way. Bump both files together. A pre-commit hook's own
dependency (e.g. something inside the black hook env) is not in `uv.lock` and has no alert
here; leave it alone.

### npm (`frontend/`)

`frontend/` is the only npm project (no root `package.json`). Direct dependencies in
`frontend/package.json` are pinned to **exact** versions (no `^`). Keep that style.

- Direct: set the new exact version in `package.json`, then `npm install --prefix frontend`.
- Transitive: first try `npm update <pkg> --prefix frontend`. If a parent's range holds it
  back, bump the parent (still within its major) instead. Use `overrides` in
  `package.json` only as a last resort, and say so in the PR, because overrides are easy
  to forget and outlive their reason.
- Packages that move together: `vue-i18n` pulls in `@intlify/*` at the same version, so
  bumping `vue-i18n` usually fixes those alerts too. Check with `npm ls` before bumping
  them separately.
- When the patched version is a new major of a transitive package and even the newest
  parent still asks for the old major, the only fix is an `overrides` entry that forces a
  major onto a package that did not ask for it. That is "ask first": tell the user who
  pulls it in, whether it is dev-only (most of this tree is: vite, vitest, vue-tsc,
  openapi-typescript, jsdom, tsx), and the options (override and let the tests prove it,
  or wait for the parent and leave the alert open).
- Check the vulnerable range, not just the name: another copy of the package outside the
  range (e.g. an old `minimatch` under `@redocly` via `openapi-typescript`) is not
  affected and needs nothing.
- `npm install` on a stale `node_modules` reports a misleading tree. Run
  `npm ci --prefix frontend` before reading `npm ls`.

Check that each patched version really landed in the lock:
`npm ls <pkg> --prefix frontend --all` and make sure no copy below `min_patched` is left.
A second, nested copy is a common reason why an alert stays open.

### Docker images, compose, GitHub Actions, uv

Bump the tag (or the action ref) to the patched one. Lockstep pins:

- `node` (`22.x`): the `FROM node:…-slim` in `Dockerfile`, the `node:…-slim` image in
  `docker-compose.debug.yml` and `node-version` in `.github/workflows/frontend.yml` move
  together. Stay on Node 22 (vitest needs 22+, CI and Docker use 22); a Node major is
  "ask first".
- `uv`: the `COPY --from=ghcr.io/astral-sh/uv:<v>` tag in `Dockerfile`, setup-uv
  `version:` in `lint.yml`, `frontend.yml` and `test.yml`, and the `astral-sh/uv-pre-commit`
  `rev:` in `.pre-commit-config.yaml` move together.
- The Python image stays on 3.12 (`requires-python`, `.python-version`, setup-uv
  `python-version` move with it, so that would be a deliberate change: ask first).
- `postgis/postgis` is pinned in `docker-compose.yml` and
  `deployment/docker-compose/docker-compose.yml` (and the backup image
  `prodrigestivill/postgres-backup-local` follows its PostgreSQL major): ask first.
  `test.yml` runs a plain `postgres` service image, which is not in lockstep with them.

## 5. Verify locally

Run only what the bump can break, but run it for real:

| Changed                     | Run                                                                                                 |
|-----------------------------|-----------------------------------------------------------------------------------------------------|
| `uv.lock` / `pyproject.toml`| `uv lock --check`, `uv run pre-commit run --all-files`, `uv run pytest` (needs `TEST_DATABASE_URL`) |
| `frontend/` npm             | `npm ci --prefix frontend && npm run typecheck --prefix frontend && npm test --prefix frontend && npm run build --prefix frontend` |
| `openapi-typescript`        | also `npm run gen:api --prefix frontend` and check `git diff frontend/src/api/schema.d.ts` (drift fails `tests/bff/test_openapi.py` and the Frontend workflow; commit a regenerated file) |
| pydantic                    | also `uv run flask bff openapi > frontend/openapi.json` and check for drift the same way            |
| pre-commit lockstep         | `uv run pre-commit run --all-files` (isort/black can reformat: commit that in the same PR)          |
| Dockerfile / compose        | `docker compose build` if Docker is available; otherwise leave it to the Docker build workflow and say so |

If something fails, read the package's changelog between the old and new version and fix
the cause. Do not pin back below the patched version to get green. If the fix would grow
past a few lines, stop and ask.

## 6. Commit

One commit, message in the repo's style (short, imperative, no prefix), listing what moved:

```
Bump vite, vue-i18n and filelock for security alerts

- vite 8.3.6 -> 8.3.7 (GHSA-…, critical)
- vue-i18n 11.4.18 -> 11.4.22, @intlify/* with it (GHSA-…, GHSA-…)
- filelock 4.2.4 -> 4.3.0 (via pre-commit)
```

End the message with the attribution lines from the session's system reminder.

## 7. PR and checks

Hand over to the `/pr` command. It pushes, opens the PR, watches the checks, and fixes
or asks. Pass a note with the alert numbers so the PR body lists them. Alerts close on their
own when Dependabot rescans `main` after the merge; the PR does not close them. Do not
merge: merging is the user's call (`/merge`).

## 8. Report

Finish with a short table: package, old → new version, alerts fixed. Then list each alert
left open and why (needs a major / held back / no patched version / waiting for the user),
each with your recommendation. Also mention any lockstep drift you noticed on the way
(e.g. the `node` tag in `docker-compose.debug.yml` ≠ `Dockerfile`, or a setup-uv
`version` ≠ the `COPY --from` uv tag), even if you did not fix it in this PR.
