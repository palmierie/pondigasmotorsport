# Watch Onboard Button Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a "Watch Onboard" button next to the Watch button on race items that have their own onboard link.

**Architecture:** Optional `onboard` URL per round in the data files. `render.js` renders it as a second, outlined button inside the existing `row-watch` wrapper; CSS lays the two buttons side by side and gives the wider button group room by extending the stacked row layout up to 1200px. `scripts/check.py` validates the URLs.

**Tech Stack:** HTML, CSS, vanilla JS (ES modules), JSON, Python 3 check script. No new dependencies.

**Spec:** `docs/superpowers/specs/2026-12-01-onboard-button-design.md`

## Global Constraints

- Static site, no build step, no new libraries.
- `onboard` is an optional per-round https URL in `data/schedule.json` and `data/results.json`. No default URL anywhere: a round without `onboard` shows no onboard button. Only values starting with `https://` render; others are ignored.
- Markup (inside the existing `<span class="row-watch">`, after the Watch button when both exist): `<a class="box onboard-btn" href="<escaped url>" target="_blank" rel="noopener">Watch Onboard<span class="visually-hidden"> (opens in a new tab)</span></a>`. Same label on schedule rows, results rows, Next Race and Latest Result cards. A round with only an onboard link renders just that button; `row-watch` and the `has-watch` class appear when either button exists.
- Outlined secondary style (like the League site link), same visual height as the green button; two buttons side by side with a ~12px gap, wrapping on narrow widths.
- Round 1 data: `"onboard": "https://www.youtube.com/live/FssjWhMk7Kg"` in both data files (Round 1 at Road Atlanta).
- Keep `python3 -I scripts/check.py` and `render.test.html` (ALL PASS) green; no nested links; no horizontal scroll at 320px; visible focus on the new button.

## Review Focus

- Schedule rows (with track tile + two buttons) and Results rows (with meta, notes, recap, Watch + Onboard) at 1280, 1201, 1200, 1100, 1024, 900, 730, 375 and 320px: no overflow, text columns not squeezed to a few characters, recap/notes never under the buttons, buttons level.
- A round with no `onboard` renders exactly as before (no extra gap, same layout as the previous version).
- A round with `onboard` but no Watch link (no `watchUrl`, no `watch`): only the onboard button shows, with a sensible layout.
- `javascript:`/`www.x.com`/non-string `onboard` values: not rendered; `check.py` reports them without crashing.
- The onboard link is escaped in the attribute; the buttons are separate anchors from the title link.
- Next Race and Latest Result cards at 375px and 320px: two buttons wrap cleanly under the text.
- Keyboard focus ring is clearly visible on the outlined Onboard button.
- The widened stacked layout (1001-1200px) does not break schedule rows without onboard links.

## File Structure

- `assets/js/render.js`, `assets/js/render.test.html`: onboard button (tests first).
- `assets/css/style.css`: button group, outlined button style, layout breakpoint.
- `scripts/check.py`: validation.
- `data/schedule.json`, `data/results.json`: Round 1 link.
- `README.md`: field docs and prompts.

---

### Task 1: Validation and data

**Files:**
- Modify: `scripts/check.py`, `data/schedule.json`, `data/results.json`

**Interfaces:**
- Produces: `check_data` reports `<file> ....onboard must start with https://` for bad values in both files (never crashes on odd values), reusing the existing https helper.

- [ ] **Step 1: Extend `check_data`** with an `onboard` check next to the existing `watch` check for schedule rounds and results rounds.
- [ ] **Step 2: Negative check** in a temp copy of `data/`: set `onboard` to `javascript:alert(1)`, `www.x.com` and the number `5` on different rounds; confirm each is reported with no crash.
- [ ] **Step 3: Add the Round 1 link** to Round 1 in both data files.
- [ ] **Step 4: Run `python3 -I scripts/check.py`.** Expected: `OK`.
- [ ] **Step 5: Commit** — `git add scripts data && git commit -m "feat: onboard link data and validation"`

### Task 2: The button (test-first)

**Files:**
- Modify: `assets/js/render.test.html`, `assets/js/render.js`, `assets/css/style.css`

**Interfaces:**
- Consumes: round `onboard` (Task 1).
- Produces in `render.js`: `raceSpans` renders the Onboard button per the Global Constraints (using the same https rule as `watch`); `withWatch` returns `" has-watch"` when either button exists; no change for rounds without `onboard`.

- [ ] **Step 1: Add failing tests** (names exact): `onboard link renders a Watch Onboard button after the Watch button`, `onboard button opens in a new tab with noopener and screen reader text`, `no onboard link means no onboard button`, `non-https onboard links are not rendered`, `onboard url is escaped in the attribute`, `onboard button shows without an official watch link`, `results row shows the onboard button`, `next race card shows the onboard button`, `latest result card shows the onboard button`, `onboard button is not nested inside another link`.
- [ ] **Step 2: Run** (`python3 -m http.server 8000`, open `http://localhost:8000/assets/js/render.test.html`). Expected: the button-present tests FAIL; the "no button" and "non-https" tests may pass already.
- [ ] **Step 3: Implement in `render.js`.**
- [ ] **Step 4: Re-run tests.** Expected: `ALL PASS`.
- [ ] **Step 5: CSS.** `.row-watch` becomes a flex group (`display: flex; flex-wrap: wrap; gap: 12px; align-items: center`) keeping its current placement rules; `.onboard-btn` is the outlined secondary button (heading font weight 600 at 1.2rem to match `.btn`, same padding minus the 1px border so heights match, hover inverts to `--ink`/`--page`); phone and card rules keep the group left-aligned and wrapping; extend the stacked "tablet" row layout's upper breakpoint from 1000px to 1200px (both the media query and any comment), checking the 1001-1200px range for rows without onboard links.
- [ ] **Step 6: Verify in browser** with scratch data (temporarily add `onboard` to a few rounds in both data files, including one results round with notes + recap and one schedule round with a tile; one round with `onboard` only), then revert the scratch data: all widths in Review Focus; keyboard focus ring on the Onboard button; both cards at 375px and 320px. Run `python3 -I scripts/check.py` (expected `OK`).
- [ ] **Step 7: Commit** — `git add -A && git commit -m "feat: Watch Onboard button"`

### Task 3: README and final verification

**Files:**
- Modify: `README.md`

- [ ] **Step 1: README:** document `onboard` (optional, per round, no default, shows a "Watch Onboard" button; example in both snippets); add an optional onboard link to the "After a race" and "Add rounds to the schedule" prompts.
- [ ] **Step 2: Final verification.** All seven pages at desktop and 375px: no console errors, no horizontal scroll; `render.test.html` `ALL PASS`; `python3 -I scripts/check.py` exits 0; the only data change vs `main` is Round 1's `onboard` in both files.
- [ ] **Step 3: Commit** — `git add -A && git commit -m "docs: onboard link field and prompts"`
