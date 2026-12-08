# Game Arcade — GitHub Pages

## Publish
1. Create a public GitHub repository (e.g. `game-arcade`).
2. Upload the **contents** of this folder to the repository root, including `.nojekyll`. Do not upload the ZIP itself or nest the entire folder. GitHub Desktop is recommended for the many puzzle files.
3. In repository Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Wait for deployment and open the URL shown in Settings > Pages.

Example: `https://USERNAME.github.io/game-arcade/`. Direct game paths: `Retroban/`, `2048/`, `Gem_Match/`, `Water_Sort/` (case-sensitive).

## Local preview
Run `python -m http.server 8000` in this folder, then visit http://localhost:8000/.

No build, API key, or backend required. Use a fresh browser context per evaluation. Ratings are not collected by this website. Original licenses and attribution are retained. See CHANGELOG.md for gameplay decisions and limitations.
