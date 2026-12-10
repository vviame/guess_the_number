# Guess the Number (Devinez le nombre)

A simple number-guessing game. The original game is a small Python console script; this project also includes a clean, simple front-end (HTML/CSS/JS) that mirrors the same logic.

## What it does

- Picks a random number between **1 and 100**
- Lets the player guess until they find the correct number
- Tells the player if the guess is **too low** or **too high**
- Counts the number of attempts
- After **10 attempts**, offers a hint (whether the number is even or odd)
- Lets the player play again after winning

## Project files

- `guess_te_nombre_game.py` — the original Python console version (kept unchanged)
- `index.html` — front-end page
- `style.css` — simple styling for the front-end
- `script.js` — front-end game logic

## Run the Python version

1. Make sure you have Python 3 installed.
2. Open a terminal in this folder.
3. Run:

```bash
python "guess_te_nombre_game.py"
```

Then follow the prompts in the terminal.

## Run the front-end version

No build step needed.

- Open `index.html` in your web browser (double-click it, or right-click -> Open with browser).

## Notes

- The Python source code was not modified.
- The front-end is intentionally simple and self-contained (no frameworks, no dependencies).
