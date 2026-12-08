# Changes
- Retroban: optional repeatable three-directional-attempt assist, including blocked attempts. Blue indicates improvement in a reverse-push distance heuristic or walking distance to a productive push; yellow indicates no estimated improvement. This is not a complete Sokoban solver: necessary detours may be yellow. Third feedback remains briefly visible. Reset clears assist. Added colored sprites and help text. Adjusted service worker paths for subfolder hosting.
- 2048: +2 points after every board-changing move (after random tile spawn) if bottom-left contains a maximum-value tile, including ties. No bonus on ineffective moves. Undo restores score. Updated instructions and tests. Original built-in AI simulation retains its original merge-only scoring heuristic.
- Gem Match: red circle, orange square, yellow hexagon, green diamond, blue octagon, purple triangle. Original canvas matching and scoring retained.
- Water Sort: randomly hide the bottom layer of round(25% of initially filled tubes) per level; empty tubes excluded. Hidden layer cannot be poured in the same action as visible layers above it, so it becomes visible before being moved. Revealed colors remain known after undo/restart. Underlying colors and generation retained; visual completion marker suppressed while concealed. Disabled external analytics for local evaluation. Added English instructions.
- Added local game launcher. Used dedicated 2048 and Gem Match archives rather than duplicate versions in web-games.

Validation: JavaScript syntax checks and 28 2048 game logic tests. Browser smoke test attempted but Chromium blocked local navigation by administrator policy; full interactive testing remains outstanding. No guarantee that every Retroban assist judgment is optimal or every Water Sort puzzle is solvable under modified reveal rules.

## GitHub Pages packaging
Added responsive game hub, return links, .nojekyll, relative manifest icons, corrected 2048 fallback and removed upstream Water Sort canonical metadata. Updated cache names. No gameplay logic changes in this packaging pass.
