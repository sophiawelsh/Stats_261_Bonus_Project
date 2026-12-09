# Water Sort

Browser puzzle: pour colored liquid between tubes until every filled tube is a single color. The game lives in `index.html` (layout, CSS, and the full game loop). `i18n.js` supplies translations. No build step.

## How a pour works

Each tube holds up to **4** layers. The array for a tube stores bottom-to-top (the last item is the visible top). Click or tap a source tube, then a destination.

You may pour only if:

- the source is not empty
- the destination is not full
- the destination is empty **or** its top color matches the source top color
- you are not pouring a already-complete tube into an empty tube (that move is blocked as a wasted step)

A pour moves the entire **run of matching color** on top of the source, as many layers as will fit in the destination.

A tube is complete when it is full and all four layers are the same color. The level is solved when every non-empty tube is complete.

## Hidden bottom layers

When a level starts, the code shuffles the **filled** tubes (empty tubes are skipped) and hides the bottom layer of about **25%** of them (`round(filledCount / 4)`).

A hidden layer is drawn gray with `?`. It cannot be poured in the same action as the visible layers above it: a pour from that tube stops one layer short of empty, so the hidden color is revealed first. Once only that bottom layer remains, it is treated as visible. Completion highlighting is not shown while the bottom is still concealed.

Undo and restart restore tube contents, but a color that was already revealed stays known (the hide set is not rebuilt on undo/restart).

The generator’s solver does **not** use this hide rule, so a deal that is solvable with all layers visible may be harder or unsolvable after hiding.

## Level generation

Difficulty scales with level: color count starts at 3 and caps at 8; levels 1–9 get two empty tubes, level 10+ tries one empty tube.

`deal()` shuffles four units of each color (Fisher–Yates) into tubes. `generate()` retries until a DFS solver finds a path (or falls back to an easier empty-tube count). The solver scores candidate pours (fill a tube, empty a tube, pour onto matching color) and treats tube order as irrelevant via a canonical state key.

## UI and persistence

- HUD: level, move count, best moves for the current level
- Undo / Restart / Next level; mute uses Web Audio beeps
- Stuck warning when no legal pour remains
- Star rating vs a simple par (`colors * 3`)
- Progress and bests stored in `localStorage` under `water_sort_progress_v1`

## Files

| File | Role |
| --- | --- |
| `index.html` | Game rules, generation, solver, rendering, input |
| `i18n.js` | Shared language strings (English plus several fallbacks) |
| `LICENSE` | MIT (original author mashukui) |
