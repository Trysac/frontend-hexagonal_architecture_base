# FORKS-A (frontend-hexagonal_architecture_base) — state

Last update: 2026-12-26 (three improvements merged; PR #4 and #5 are open at CodelyTV)
Phase: F1 — Improvements merged in this fork; the upstream PRs wait for the maintainer

## Waiting on Miguel
- Nothing.

## Blocked
none

## Next step
- `test/maps-locations-tests` has no PR yet: the plan is two open at a time, so it waits until #4 or #5 closes
- After a PR is merged or closed upstream: delete its branch and update "Cambios en este fork"

## Blocks
| Block | Content | Status | Verify |
|---|---|---|---|
| B1 | Sync, diagnosis, 3 PR branches, docs and validation | done | `bash scripts/validate.sh` |
| B2 | Open the PRs to CodelyTV (max 2 at a time) | done for #4 and #5 (opened 2026-11-21 with Miguel's OK); test/maps-locations-tests queued | `gh pr list -R CodelyTV/frontend-hexagonal_architecture-course --author Trysac` |
| B3 | Merge the improvements into this fork's `main` | done 2026-12-26 | the three lessons went from failing suites to 5, 4 and 5 passing tests; older type errors remain in 03-testing (7) and 06-different-approaches (6) |
