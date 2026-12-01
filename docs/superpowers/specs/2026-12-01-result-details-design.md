# Result Details: Qualifying, Start Position and Recap

## Intent
Each result can show where Eric qualified, where he started (only when different) and a short race recap, so the Results page tells the story of a race, not just the finish.

## Goals
- Three new optional fields on a result in `data/results.json`: `qualified`, `started`, `recap`.
- A labeled stats line: "AM · Qualified P28 · Started P30 · Finished P31". `started` shows only when it differs from `qualified`.
- The recap is always visible under the stats on the Results page; a blank line in the text starts a new paragraph.
- The home page's Latest Result card shows the same stats line but not the recap.
- Everything stays optional: results without the new fields look as they do now.

## Non-goals / anti-goals
- No expand/collapse for the recap (owner chose always visible for now; revisit if recaps get long).
- No recap on the home page card; no photo or video embeds in recaps.
- Never print "undefined", empty labels or stray separators.

## Design (approved by the owner in conversation)
- **Fields:** `qualified` and `started` are short strings in the same format as `position` ("P28"); `recap` is plain text, escaped on output, split into paragraphs on blank lines. The existing `notes` line stays as the one-line aside.
- **Stats line (the `row-meta` line):** parts in order: class; "Qualified X" if `qualified`; "Started X" if `started` is present and differs from `qualified` (compared ignoring case and spaces); the finish: `P<number>` shows as "Finished P31", anything else ("DNF", "DSQ", "Upcoming") shows as typed. Joined with " · ".
- **Recap:** a block under the notes line, spanning the text columns (never under the Watch button), set in the body font at a comfortable reading width.
- **Layout fix needed:** the Watch button is pinned to the first row, last column (so a taller row never drops it down), which also fixes the old uneven button height on Results.
- **Docs:** README documents the fields and the "After a race" prompt asks for qualifying, start and recap.

## Constraints
Static, no build step; keep accessibility rules (no sideways scroll at 320px, contrast, escaping); `scripts/check.py` and render tests stay green. Real Round 1 values for the new fields come from the owner, so no data is invented.

## Left to the builder
Exact recap typography and spacing; tablet-layout details.
