# Garden Moves (project CLAUDE.md)

@docs/PLAYBOOK.md

Single source of truth for this repo. Global rules in `~/.claude/CLAUDE.md` also apply.
Plan: `docs/PLAN.md`. Status: parked since June 2026 (parked 2026-12-04).

## What it is
Free, private mind/body/soul companion. Static PWA, plain HTML/CSS/JS, no build step.
3D coach via self-hosted Three.js in `lib/`. All progress stays on the device. Public
site: www.gardenoosh.com (see `CNAME`). Remote: SamuelLClemens/NoRunJustFun (`origin`).

## Layout
- `index.html`, `css/`, `js/` (app, `js/data/*` content tables), `sw.js` (offline precache)
- `models/`, `icons/`, `lib/`, `_headers` (host security headers), `manifest.webmanifest`
- `scripts/serve.py` (local server), `scripts/validate_content.py`, `tools/clean_glb.py`
- `docs/`: content-spec, rig-spec, finance-audit, learning audits, security-headers

## Hard rules
- Never commit to `main`. Branch, PR, then Claude merges its own PR once CI is green and cleans
  up (owner rule, 2026-12-04). Never bypass a check. (Two direct commits, a86ae74 and
  89d3d06, broke this in June 2026; accepted as history.)
- Bump `CACHE_VERSION` in `sw.js` with every shipped change, or installed apps stay stale.
- Every `PRECACHE` path must exist or the service worker install fails. Check after edits.
- Safe for a body-aware audience: no crunches, sit-ups or full planks (diastasis-recti aware).
- No secrets, tokens or PII. No accounts, no tracking; data stays on the device.
- No em dashes in text the owner reads.
- Legal or consent questions: the owner decides; Claude gives no legal advice, presents neutral options.

## Verify
- Serve locally: `python3 scripts/serve.py`. Check content: `python3 -I scripts/validate_content.py`.
- Parse-check edited JS with `jsc -m FILE` (no Node on this machine).
- Real rendered screen, including 375 px width, before calling a visual fix done.

## Known facts
- Deploy target: the code and `_headers` target Cloudflare Pages (commit 83351ad); the README
  still says GitHub Pages. Confirm the real host before any deployment claim.
- `oldorigin` is a legacy remote (no-run-just-fun). Do not push there.
- No automated CI in this repo (no `.github/`).
