# Sudoku Online

A free, ad-free Sudoku game for the browser, with **endless numbered levels**, a **daily puzzle** and four difficulty modes. Every puzzle has exactly one solution.

**▶ Play it on [WebGame.fun](https://webgame.fun/)**, a site with free browser games (no download or sign-up). It also runs on this repository's GitHub Pages site.

## Features
- **Levels:** an endless run of numbered levels. Level N is the same puzzle for everyone, and it gets harder as N grows (40 clues at levels 1 to 3, one fewer every three levels, down to 25 from level 46). Solve a level to unlock the next, go back to any solved level, and earn up to 3 stars (3 = no mistakes and no hints, 2 = up to 2 mistakes and no hints, 1 = otherwise).
- **Daily puzzle:** everyone gets the same puzzle on the same date. It is seeded by the date, so no server is needed.
- **Easy, Medium, Hard and Expert:** 40, 33, 28 and 25 starting clues.
- **One solution guaranteed:** after each clue is removed, a backtracking solver checks the puzzle still has exactly one solution. If not, the clue is put back.
- **Helpers:**
  - Notes (pencil marks), which clear themselves when you place a digit in the same row, column or box.
  - Undo and hints. A hint fills the selected square, or the empty square with the fewest options.
  - Mistakes are highlighted and counted.
  - Highlights for the selected row, column and box, and for matching digits.
  - Each digit button shows how many of that digit are still to place.
- **Autosave:** the game is saved in your browser, one save per mode, plus your level progress.
- **Light and dark** themes follow your system setting.
- **Keyboard:** 1–9 enter, 0 or Backspace erase, N notes, Z undo, H hint, arrow keys move.
- Responsive layout that fits phones, desktops and iframes.

## Credits
- The full random grids are made with **[sudoku.js](https://github.com/robatron/sudoku.js)** by Rob McGuire-Dale (MIT license). The file `sudoku.js` is included unchanged, and its license is in `LICENSE-sudoku.js.txt`.
- The game interface, clue removal with the uniqueness check, the daily seed, notes, hints, autosave and layout were written for WebGame.fun.

## Run locally
Serve the folder with any static web server and open `index.html`. The page loads `sudoku.js` from the same folder.

## License
MIT for the game code; see [LICENSE](LICENSE). `sudoku.js` keeps its own MIT license.
