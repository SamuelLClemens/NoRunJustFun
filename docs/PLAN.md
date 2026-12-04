# Garden Moves plan

Status: parked (2026-12-04). Nothing is in flight. Revive by running `/slice` on an item below.

## Verified on 2026-12-04
- Audit branch `fix/audit-low-effort-a11y-correctness` exists locally and is fully merged into main (0 commits ahead). No lost work.
- `sw.js` no longer precaches `finance.js` or `finance-screen.js`. Every quoted precache path exists on disk. Only `js/data/badges.finance.js` remains, and it exists.
- Main holds two direct commits without a PR (a86ae74, 89d3d06). Accepted as history; PR-only from now on.

## Open items (all optional, none started)
1. Coach eye bulge: confirm on a real phone that seating 0.60 looks right (last owner question unanswered).
2. Audit medium and high items unverified in code: focus on route change, Blitz timer, tier alerts, contrast tokens, `closePool` guard in `sessionEngine.js`.
3. Dossier-style checks: lesson counts and the 60 percent quiz threshold, logo and emoji, never tested after the June expansion.
4. README says GitHub Pages; code targets Cloudflare Pages. Decide the real host, then correct the README.
5. Add a PR-only guard or CI (none exists today).

## Branch cleanup (owner approves the list before anything is deleted)
- Local unmerged: chore/untrack-claude, feat/v1-app, feat/v1-scaffold, feat/you-got-this-old, fix/final-audit, tmp-merge-test.
- origin unmerged: chore/untrack-claude, feat/avatar-lifelike-polish, feat/fingers-hair-sway, feat/v2-living-coach-natural-voice, feat/yoga-practice-style, fix/final-audit, fix/realistic-watchdog.
- Whole legacy remote `oldorigin` (no-run-just-fun): remove only if unused.
- Merged branches that still exist on origin (for example chore/remove-dead-modules, feat/coach-cast) can be deleted after the owner agrees.
