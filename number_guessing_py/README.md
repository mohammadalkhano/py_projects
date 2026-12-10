# Number Guessing Game

A two-player terminal game: guess a secret 4-digit code. Each digit is 0–9, and digits can repeat.

## How to play

1. Both players enter their names.
2. The game picks a secret code, for example `3 8 0 8`.
3. Enter a guess as four digits separated by spaces:

   ```
   Enter a number of 4-digits between 0-9 with space between (e.g: X X X X): 3 1 8 5
   ```

4. You get one hint per position:

   | Hint | Meaning |
   | --- | --- |
   | `*` | Correct digit in the correct position |
   | `+` | The digit is in the code, but in a different position |
   | `-` | The digit is not in the code |

   For the example above, `3 1 8 5` gives `* - + -`.

5. Keep guessing until all four hints are `*`.

## Running

From this folder:

```sh
python src/number_guessing.py
```

You can also run it with Docker; see the [top-level README](../README.md).

## Project layout

```
number_guessing_py/
├── requirements.txt       # empty: standard library only
└── src/
    ├── number_guessing.py # game loop, input handling, hints
    └── player.py          # Player class (name, score)
```

## Known issues / TODO

- **Screen clearing fails on Linux and macOS.** The game calls `os.system("cls")`, which only works on Windows. Elsewhere you'll see a `cls: not found` message and the screen won't clear.
- **The 5-guess limit isn't enforced yet.** The intro text mentions it, but you can guess indefinitely.
- **Turns don't alternate and scores never change.** Both names are shown, but there is no per-player turn or scoring logic.
- **Hints for repeated digits can be misleading.** A digit that appears once in the code can get `+` in more than one position.
- **The "more than / less than" hint isn't implemented.** The intro text mentions it, but only the `*` / `+` / `-` hints appear.
- **Non-numeric input on the first guess crashes the game.** For example, typing `a b c d` before any valid guess raises an `UnboundLocalError`.
