# Fisch Santa’s Wish Risk Checker

A single-page tool for choosing which rod to wish for during Fischmas 2026.

## Setup
Download `index.html` and open it in a modern browser. There is nothing to install or build. Fonts need an internet connection; offline, system fonts are used.

To share it, upload `index.html` to a static host such as GitHub Pages or Netlify.

## How to use
1. Optionally enter your level and goal. Set **Wishes** to 2 only if you have the Wish Ticket.
2. Read the recommended pick at the top.
3. Tick **I own it** on rods you already have.
4. Press **I’m doing that** to save a choice in **My wish**.
5. Tick **Compare** on 2 to 4 limited rods for a side-by-side table.
6. **Spin the wheel** to pick your second wish from the ticked rods. Choose your first wish before spinning. Every rod on the wheel has an equal chance.
7. Search or filter the database: limited, left the game, Fischmas, Fishgiving, Summer, obtainable, not wishable.

Your choices are not saved after a reload. Nothing is sent to the game: type the rod’s name into Santa’s letter to make your wish. Wishing is expected December 24–26, 2026.

## What’s in it
- 291 rods, plus 3 rows for excluded categories (developer, creator and trophy rods).
- Lure, Luck, Control, Resilience, level and availability, typed in from a copy of the Fisch wiki table. Max Kg and most sources are not included.
- Abilities and notes for the hand-researched rods, checked December 22, 2026. Others show “Not verified”.

## Scoring
Out of 100: scarcity 35, usefulness 25, unique ability 15, difficulty 15, long-term value 10. Still-obtainable and current-event rods are capped at 55. A level above yours costs 10, and a matching goal adds 8. Ratings are judgments, not game statistics. Rods without research get a rough score from Luck.

## Limits
- No official 2026 list of wishable rods was found, so no rod is confirmed eligible.
- Level locks on wished rods are uncertain.
- Stats were typed by hand and may contain errors. Check any rod you plan to wish for.
- Not tested in the game or visually in a browser.

## Editing the data
In `index.html`:
- `R` holds the researched rods: name, state, lure, luck, control, level, source, ability, [useful, ability, difficulty, long-term], role, note.
- `W.now` and `W.gone` hold the wiki rows: name, lure, luck, control, resilience, level (optional). `i` means infinite. Rows are separated by `;`.
- `EV` lists current event rods and `DEV` lists rods marked not wishable.
