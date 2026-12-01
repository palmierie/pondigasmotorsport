# Result Details Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Results can show qualifying position, start position (only when different) and an always-visible race recap.

**Architecture:** Three optional fields on results in `data/results.json`. `render.js` builds a labeled stats line (`row-meta`) and, for Results rows only, a `row-recap` block; CSS lets the recap span the text columns and pins the Watch button to the first row. `scripts/check.py` validates the new fields.

**Tech Stack:** HTML, CSS, vanilla JS (ES modules), JSON, Python 3 check script. No new dependencies.

**Spec:** `docs/superpowers/specs/2026-12-01-result-details-design.md`

## Global Constraints

- Static site, no build step, no new libraries.
- Fields (all optional): `qualified` (string like "P28"), `started` (string like "P30"), `recap` (string, plain text; blank line = new paragraph).
- Stats line = `row-meta`, parts joined by " · ", in this order: class; "Qualified <qualified>"; "Started <started>" only if `started` is present and differs from `qualified` (compare after trimming and ignoring case); the finish: `position` matching `/^P\d+$/i` renders "Finished <position>", any other value (DNF, DSQ, Upcoming) renders as typed. Empty parts are skipped; if no parts remain, no `row-meta` element.
- Recap: `<div class="row-recap"><p>...</p>...</div>` after the notes line and before the Watch button, only for Results page rows (not the Latest Result card, not schedule rows); text escaped; paragraphs split on blank lines (`/\n\s*\n/`), trimmed, empties dropped; no element if nothing remains.
- The Latest Result card shows the stats line but no recap.
- Existing `notes`, `photo`, `logo`, `watch` behavior unchanged.
- Never print "undefined"/"null"; no horizontal scroll at 320px; text contrast >= 4.5:1.
- Keep `python3 -I scripts/check.py` and `render.test.html` (ALL PASS) green. Do not invent result data: Round 1's real qualifying/start/recap values come from the owner.

## Review Focus

- A long recap (3 paragraphs, 600+ characters) on a Results row with the Watch button, at desktop, tablet (~730px), 375px and 320px: no overflow, recap never runs under the button, button stays at the top right of the row.
- A recap containing `<`, `>`, `&` and quotes is escaped (no markup injected).
- `started` equal to `qualified` (including different case/spaces) shows nothing for Started; a missing `started` shows nothing; a different `started` shows "Started P30".
- A result with only `position` (and old fields) renders as before except for the "Finished" label on P-numbers.
- DNF/DSQ/Upcoming show as typed with no "Finished" prefix; "Upcoming" with qualified set still reads sensibly.
- Notes and recap both present: order is stats, notes, recap.
- The Latest Result card (with a logo tile and Watch button) at 375px and 320px with a long stats line: wraps cleanly, no recap shown.
- `check.py` rejects non-string `qualified`/`started`/`recap` without crashing.

## File Structure

- `assets/js/render.js`, `assets/js/render.test.html`: stats line and recap (tests first).
- `assets/css/style.css`: recap block, spans, Watch button pinning, tablet/phone rules.
- `scripts/check.py`: field validation.
- `README.md`: fields, example, prompts.

---

### Task 1: Validation

**Files:**
- Modify: `scripts/check.py`

**Interfaces:**
- Produces: `check_data` reports, for results rounds, `results.json seasons[i].races[j].<field> must be text` when `qualified`, `started` or `recap` is present and not a string (never crashes on odd values).

- [ ] **Step 1: Add the check** inside the results loop of `check_data`.
- [ ] **Step 2: Run `python3 -I scripts/check.py`.** Expected: `OK` (no data uses the fields yet).
- [ ] **Step 3: Negative check** in a temp copy of `data/`: set `qualified` to the number `5`, `started` to `["x"]` and `recap` to `7`; confirm three problems are reported and nothing crashes.
- [ ] **Step 4: Commit** — `git add scripts && git commit -m "feat: validate result detail fields"`

### Task 2: Stats line and recap (test-first)

**Files:**
- Modify: `assets/js/render.test.html`, `assets/js/render.js`, `assets/css/style.css`

**Interfaces:**
- Consumes: result fields `class`, `qualified`, `started`, `position`, `recap`.
- Produces in `render.js`: `raceSpans` builds `row-meta` per the Global Constraints rule (used by Results rows and the Latest Result card); a new option `recap: true`, passed only by `renderResults`, appends the `row-recap` block after `row-notes` and before the Watch button.

- [ ] **Step 1: Update and add failing tests** in `render.test.html` (names exact). Update `result row shows meta joined by a middle dot` to expect `Class A · Finished P1`. Add: `stats line shows qualified, started and finished`, `started is hidden when it matches qualified`, `started match ignores case and spaces`, `started is hidden when missing`, `started shows when it differs`, `DNF shows as typed without a finished label`, `upcoming shows as typed`, `recap renders as paragraphs`, `recap is escaped`, `empty recap renders nothing`, `recap comes after notes and before the watch button`, `latest result shows stats but no recap`, `result without new fields has no recap block`.
- [ ] **Step 2: Run** (`python3 -m http.server 8000`, open `http://localhost:8000/assets/js/render.test.html`). Expected: the new tests and the updated one FAIL; guard tests may already pass.
- [ ] **Step 3: Implement in `render.js`** per the interfaces.
- [ ] **Step 4: Re-run tests.** Expected: `ALL PASS`.
- [ ] **Step 5: CSS.** Add `.row-recap` (spans the text columns exactly like `.row-notes`: add `.row-recap` to every selector that lists `.row-notes`, including the `has-watch` span rules and the phone and tablet rules; in the tablet band, give `.row-recap` the same column as the other text spans for rows with and without a tile), `max-width: 62ch`, paragraphs `margin: 0 0 .8em`, last paragraph no bottom margin, a little top margin, body font, `--ink` color. Pin the Watch button on desktop: `.row.has-watch .row-watch { grid-row: 1; grid-column: -2; }`, with phone rules resetting `grid-row` and `grid-column` to auto, and the tablet band keeping its own placement.
- [ ] **Step 6: Verify in browser** (temporarily add `qualified`, `started` and a long 3-paragraph `recap` with `<b>x</b>` and an ampersand to Round 1 in a scratch edit of `data/results.json`, then revert): `/results/` at desktop, ~730px, 375px, 320px (no overflow; recap not under the button; button at the top right); home Latest Result card at 375px and 320px; a DNF variant. Restore the data. Run `python3 -I scripts/check.py` (expected `OK`).
- [ ] **Step 7: Commit** — `git add -A && git commit -m "feat: qualifying, start position and recap on results"`

### Task 3: README and final verification

**Files:**
- Modify: `README.md`

- [ ] **Step 1: README:** add `qualified`, `started` and `recap` to the result example and field list (explain: `started` only shows when it differs; blank line = new paragraph; keep recaps short), and update the "After a race" prompt to ask for `<qualified P#>`, `<started P# if different>` and `<recap>`.
- [ ] **Step 2: Final verification.** All seven pages at desktop and 375px: no console errors, no horizontal scroll; `render.test.html` shows `ALL PASS`; `python3 -I scripts/check.py` exits 0; `git status` clean except intended files and `data/results.json` unchanged from `main`.
- [ ] **Step 3: Commit** — `git add -A && git commit -m "docs: result detail fields and prompt"`
