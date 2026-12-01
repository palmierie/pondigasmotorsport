# "Watch Onboard" Button: Design

## Intent
Eric also streams an onboard POV on his own YouTube channel. Race items get a second button, "Watch Onboard", next to "Watch", linking to that stream.

## Goals
- A "Watch Onboard" button beside the green "Watch" button on every race item: Schedule rows, Results rows, and the home page's Next Race and Latest Result cards.
- It appears only for rounds that have their own `onboard` link (no default link, no channel fallback): a race without an onboard stream shows no button.
- Round 1 gets its link now: https://www.youtube.com/live/FssjWhMk7Kg (checked: the video "Eric Palmieri - Porsche 911 GT3 Onboard - Road Atlanta - Foxxtecca The League Rd 1").

## Non-goals / anti-goals
- No default onboard link; no auto-detection of streams; no embedded player.
- Must not make rows unreadable on laptop-sized screens, and must not nest links.

## Design (approved by the owner in conversation)
- **Data:** optional `onboard` (https URL) on any round in `data/schedule.json` and `data/results.json`. Non-https values are ignored when rendering and rejected by `scripts/check.py`.
- **Markup:** the existing `row-watch` wrapper holds both buttons: the green `.btn.watch-btn` first, then an outlined `.box.onboard-btn` "Watch Onboard" (same label on schedule and results items). Both open in a new tab (`target="_blank" rel="noopener"`) with the hidden "(opens in a new tab)" note. A round with only an onboard link shows just that button.
- **Style:** the onboard button is the site's outlined secondary button (like "League site"), matched in height to the green one; the two sit side by side with a small gap and wrap on narrow widths.
- **Layout:** the wider button group is a layout risk on laptop-size screens (about 1000 to 1200px), so the stacked "tablet" row layout (tile | stacked text | buttons) extends up to 1200px.
- **Docs:** README documents `onboard` and the prompts offer an optional onboard link.

## Constraints
Static, no build step; keep accessibility rules (focus visible on the outlined button, no nested links, no sideways scroll at 320px); `scripts/check.py` and render tests stay green.

## Left to the builder
Exact gap and wrapping; vertical alignment of the two buttons.
