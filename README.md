# Over & Out

A ball-by-ball cricket card game for one player against the computer. It runs entirely in the browser from a single file, `index.html`, with no build step and no server.

## How it plays

Two packs of 55 cards: five suits (Balls, Bats, Stumps, Pads, Gloves), numbered 1 to 11. On each ball the bowler plays a card and the batter answers with one:

- Same suit, higher: runs, by how much higher (1–3 = 1, 4–5 = 2, 6 = 3, 7–9 = 4, 10 = 6)
- Same suit, equal or lower: blocked (middle order can't block with a 1, tail-enders with a 1 or 2)
- Other suit, equal or higher: covered, a dot ball
- Other suit, lower: out, with the dismissal set by the two suits

No balls, wides and byes come from the cards too. The full rules are under **How to play** in the game.

## Saving

The match saves itself after every ball, so closing the page and coming back carries on where you left off. **Saved games** keeps named saves and can download or load a backup file to move a match to another device. Saves live in the browser's local storage, so each browser and device keeps its own.

## Putting it on GitHub Pages

1. Create a new public repository on GitHub (for example `over-and-out`).
2. Upload `index.html` (and this README) to the repository's main branch.
3. In the repository, open **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute the game is live at `https://<your-username>.github.io/over-and-out/`.

The page loads two typefaces from Google Fonts. Without internet access it falls back to system fonts and plays the same.
