# Terminal Maze Game (C)

An introductory programming coursework project inspired by maze-chase games. It uses C and ncurses to implement a terminal interface, multiple difficulty levels, player scores and saved game state.

## Build and run

Install a C compiler and ncurses development headers (on macOS, the system SDK normally includes ncurses; on Debian/Ubuntu, install `libncurses-dev`).

```sh
cc pacman.c functions.c -o pacman -lncurses
./pacman
```

Run from the repository root so the program can find the map files.

## Controls

- `W`, `A`, `S`, `D`: move (lowercase).
- `P`: pause (lowercase).

## Source layout

| File | Purpose |
| --- | --- |
| `pacman.c` | Menu, accounts and game loop |
| `functions.c`, `functions.h` | Map loading, movement, rendering and persistence |
| `mapA.txt`, `mapB.txt`, `mapC.txt` | Level data |

## Limitations

This is an early educational implementation, not a production authentication system. Account data is stored locally as text, and the original code has known input-validation and file-handling limitations. Use only dummy account details.
