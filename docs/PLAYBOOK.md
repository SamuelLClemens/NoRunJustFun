# Playbook: Garden Moves (folder Movin, public name gardenoosh)

Loaded every session through `@docs/PLAYBOOK.md` in `CLAUDE.md`. It is this project's working
tool: follow it, and add to it. Max 100 lines; move detail into a `docs/` file and link it.

## How to use it
- Start: it is already in context. Follow section 1, then the read map (section 2). Do not explore.
- During: the same turn the owner states an idea, decision or rule, write it down (section 9).
- A trap hit twice, or a command that took trial and error: one dated line in section 7.
- End: `/handoff` lists what changed in this file. The owner has the final say on every decision.

## 1. Start of session
1. Status first: parked since 2026-12-04, and the owner paused all building on 2026-12-10. Do not start
   a build session until the owner reopens it in words. Playbook and docs updates are allowed.
2. Model and effort question first (global rule 2). Read plan limits.
3. Read `docs/PLAN.md` only (21 lines, open items). There is no HANDOFF file.
4. `git fetch`, `git branch --show-current`, `git status`. Branch and PR, never `main`.

## 2. Read map (read only this, skip the rest)
- Open items: `docs/PLAN.md`. Content tables: `js/data/*`, content rules `docs/content-spec.md`.
- 3D coach: `docs/rig-spec.md`, `tools/clean_glb.py`. Headers: `docs/security-headers.md`, `_headers`.
- Audits (history, read only for the item named): `docs/finance-audit.md`, `docs/learning-audit.md`.
- Skip: `models/`, `*.fbx`, `lib/` (self-hosted Three.js), `you-got-this-design/`.

## 3. Run it locally
```bash
python3 scripts/serve.py
```

## 4. Before any push (local, in this order)
1. `python3 -I scripts/validate_content.py`.
2. Parse-check edited JS: `jsc -m FILE` (no Node here). Grep the diff for the em dash character.
3. Every `PRECACHE` path in `sw.js` must exist, or the service worker install fails.
4. Real rendered screen at 375 px before calling a visual fix done.

## 5. Release or deploy
- Bump `CACHE_VERSION` in `sw.js` with every shipped change, or installed apps stay stale.
- Deploy target: the code and `_headers` target Cloudflare Pages; the README still says GitHub Pages.
  Confirm the real host before any deployment claim. Public site: www.gardenoosh.com (`CNAME`).

## 6. Push, PR, merge
1. Remote `origin` is `SamuelLClemens/NoRunJustFun`. `oldorigin` is a legacy remote: never push there.
2. There is no CI in this repo (no `.github/`). A PR with no CI run is not green: say so and ask the owner.
3. One push per finished change (global rule 5b). Stage named files only.

## 7. Traps and lessons (dated, newest last)
- Entries before 2026-12-19 are undated.
- Two direct commits to `main` (a86ae74, 89d3d06) happened in June 2026: PR only from now on.
- Safe for a body-aware audience: no crunches, sit-ups or full planks (diastasis-recti aware).
- Local unmerged and origin unmerged branches are listed in `docs/PLAN.md`: the owner approves any deletion list first.

## 8. Needs the owner
- Coach eye bulge: confirm on a real phone that seating 0.60 looks right (last question, unanswered).
- Which host is real (Cloudflare Pages or GitHub Pages), and whether to add a PR-only guard or CI.
- The owner decides everything. Legal, HR or contract points: Claude gives no advice, presents neutral options, and the decision is recorded with its date (section 9).

## 9. Keep list (never lose anything)
- Backlog file: `docs/PLAN.md` (open items 1 to 5). Every idea the owner mentions is written there in the same
  turn. An entry leaves only when it ships (note the PR) or the owner drops it in words.
- Decisions (date, decision):
  - 2026-12-19: every project has this playbook; "gardenoosh" is Garden Moves, the Movin folder (owner).
  - 2026-12-10: all building for Garden Moves is paused (owner). 2026-12-04: parked; no accounts or tracking, data stays on the device.
  - 2026-12-04: Claude merges its own PR once CI is green (no CI exists here yet).
- Open threads: README host wording; audit items in `docs/PLAN.md` item 2 and 3.

## 10. End of session
Run `/handoff`. Put new lessons in section 7, new decisions in section 9, and name each change in
the handoff under "Playbook changes".
