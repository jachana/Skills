---
name: express-release
description: >-
  Fast promotion of the integration branch (develop) to the release branch (master/main) for small, low-risk
  releases: version pick, targeted gates only (regression suite + touched-area tests + migration head check),
  dev deploy check, sandbox smoke only where tax/payment code changed, short Riesgo-focused checklist,
  PR develop→master, merge, tag, prod verify, board moves. Same tag/audit trail as /release, a fraction of the time.
  Use when the user says "/express-release", "release express", "release rápido", "express release", "hotfix release",
  or asks for a quick/small release. If the range is big or risky it escalates to /release.
  Uses board.py (project-management/scripts/board.py) or the repo's own board CLI.
---

# Express release: integration → release branch

`INT` = integration branch (default `develop`), `REL` = release branch (default `master`/`main`).
The repo's CLAUDE.md wins over this skill for branch names, test commands, deploy targets and list names.
Full ceremony lives in `/release`. This skill keeps the **safety gates that protect money, tax docs and data**
and drops the full-suite run, the long click-path guide and the full walkthrough.

Reply in the user's language (EN/ES). Release notes in the language the client reads (Conico: Chilean Spanish).

## Model & effort
| Phase | Model | Effort | Why |
|---|---|---|---|
| Range, version, board moves, tag | haiku | low | mechanical |
| Targeted tests, migration head check | haiku | low | run + read output |
| Escalation check + Riesgo read of the diff | opus | high | money, tax, migrations, auth |
| Checklist + release notes | sonnet | medium | short client-facing text |

## Gates (stop at the first red)
| # | Gate | Evidence kept |
|---|---|---|
| E1 | Range non-empty and `INT` contains `REL` | commit count |
| E2 | Escalation check passes (see below) | decision line |
| E3 | Targeted tests green at `RC_SHA` (regression suite + touched modules) + frontend build | pass/fail counts |
| E4 | Migrations: one head, new revisions read | head id |
| E5 | Dev deploy of exact `RC_SHA` healthy (only if dev is not already on it) | deploy id + sha |
| E6 | Sandbox smoke for tax/payment flows (only if touched) | ids/folios |
| E7 | Riesgo items ticked by the user (short checklist) | ✅/❌ per item |
| E8 | Prod deploy healthy on the tagged sha | deploy id + health |

## 1. Freeze the range
- `git fetch origin --tags`. Range = `origin/$REL..origin/$INT`. Empty → stop.
- `git merge-base --is-ancestor origin/$REL origin/$INT` must succeed. If not → merge `REL` back into `INT` via PR first.
- `RC_SHA = git rev-parse origin/$INT`. Everything below tests this sha. Ask the user to hold merges to `INT` until the tag.

## 2. Escalation check (E2) — go to `/release` instead only if:
- Any destructive migration in range (drop/rename column, data rewrite, NOT NULL on populated table).

PR count, migration count and other risk areas do NOT escalate.

Escalation message: one line saying the migration that triggered it, then stop. The user decides.

## 3. Pick the version
- Last tag: `git describe --tags --abbrev=0 origin/$REL`. Format `vMAJOR.MINOR.PATCH` (legacy `vX.Y` = `vX.Y.0`).
- Range has a new feature or user-visible behavior change → minor bump. Only fixes/copy/perf → patch bump.
- Hotfixes share the patch number. Major only on the user's call.
- State the choice + one-line reason.

## 4. In-app changelog (if the repo has one)
- Conico: `frontend/src/data/novedades.ts` → add `vX.Y.Z` entry, client-facing lines by module, no PR numbers.
- Via a PR to `INT` **before** freezing, so it lands in `RC_SHA`. Skip the PR if it already exists in range.

## 5. E3 — targeted tests at RC_SHA
- Clean worktree: `git worktree add ../<repo>-rc <RC_SHA>`. Foreground, wait for result.
- Run: regression suite (`tests/regresiones` / `npm run test:regresiones`) + tests for the modules whose files changed in range (use `git diff --name-only origin/$REL..origin/$INT`) + frontend build.
- Do **not** run the full suite. Red → fix via `/ship` on `INT`, re-freeze, repeat E3.
- Never mark a failure "flaky" without the user's OK.

## 6. E4 — migrations
- `alembic heads` (or the repo's equivalent) → exactly one head.
- List new revisions in range and read each one. Any destructive op → escalate (step 2).

## 7. E5 — dev deploy (conditional)
- If the dev app already runs `RC_SHA` and is healthy → record it and skip.
- Otherwise deploy `RC_SHA` on dev (`coolify-deploy` skill) and check health endpoint, app load, login.

## 8. E6 — sandbox smoke (conditional)
- Only if range touches tax-doc, payment or webhook code: emit one document of each affected type in sandbox, check folio, PDF and provider status. Record ids.
- Not touched → skip and say so in the report.
- Sandbox failure blocks the release unless the user waives it in writing (put the waiver in the PR body).

## 9. E7 — short checklist
- Build a checklist of **Riesgo items only** (money/totals, tax docs, migrations, permissions, deletes, external integrations) plus one line per card in range: `- [ ] <screen> → <action> → <expected>  (PR #n)`.
- Cap it at ~10 minutes of walkthrough. Anything longer → escalate to `/release`.
- Hand it to the user (file path or inline). Every item ✅ or waived before continuing. ❌ → `Bugs` card, then fix via `/ship` and re-freeze, or drop the PR (revert on `INT`). User decides.

## 10. Promote: PR → merge → tag
- `gh pr create --base $REL --head $INT --title "Release vX.Y.Z" --body <summary + checklist + gate evidence table>`.
- Confirm PR head sha == `RC_SHA`. Merge with a merge commit (`gh pr merge --merge`, never delete `INT`).
- `git fetch origin && git tag -a vX.Y.Z <merge sha on REL> -m "Release vX.Y.Z: <summary>" && git push origin vX.Y.Z`.

## 11. E8 — prod deploy
- Verify prod runs the merge sha (`coolify-deploy` if it doesn't auto-deploy): status running, commit == merge sha, health green.
- Smoke: login + read-only check of the Riesgo areas. No test tax docs in prod.
- Red → roll back to the previous tag's deploy first, then investigate.

## 12. Close out
- Board: cards in range → released list with label `vX.Y.Z` (create if missing). Only after E8.
- Short release notes (client-facing, Chilean Spanish if Conico) — draft only, the user sends.
- `git worktree remove ../<repo>-rc`.
- Report: version, gate table with evidence, PR + tag links, prod deploy id, which conditional gates were skipped and why.

## Rules
- ⚠ Only `/release` and `/express-release` merge into `REL` or create tags.
- ⚠ Release exactly what was tested: `RC_SHA` == PR head == tagged merge's second parent.
- ⚠ Escalate to `/release` rather than stretching this flow.
- ⚠ Never tag before E1–E7 are green; never mark cards released before E8.
- ✅ Keep evidence (counts, ids, shas) in the PR body.
