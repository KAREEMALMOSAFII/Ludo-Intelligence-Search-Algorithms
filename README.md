# Ludo (Java)

[![CI](https://github.com/KAREEMALMOSAFII/ludo-intelligence-search-algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/KAREEMALMOSAFII/ludo-intelligence-search-algorithms/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A console Ludo game written in plain Java: board model, tokens, dice and a turn loop, with an `ExpectiMinMax` computer player sketched but **not finished yet**.

It started as a university project on game-playing search algorithms. Ludo is a good fit for one of them: moves depend on a dice roll, so the right tool is an expectiminimax search with chance nodes, which is what the commented-out code in `Game.java` begins to build.

## Status

| Part | State |
| --- | --- |
| 52-cell circular track, home paths, safe zones, goal cells | Done (`Board`, `Cell`) |
| Tokens, dice, players, three-sixes forfeit rule | Done (`Token`, `Dice`, `Player`) |
| Movement rules: blocked by two of your own tokens, captures on landing | Implemented in `Token` (`canMove`, `killTokensOnCell`) |
| Console board rendering and human turn input | Done, with limitations below |
| Entering the end zone | Partly done: a `TODO` in `Token` notes it builds a new cell instead of reusing the board's |
| Computer player using ExpectiMinMax | Sketched in comments in `Game.computerMove()`, not active |

Known limitations in the current code:

- `computerMove()` is an empty method, so computer players do not move yet, in either game mode.
- A human move always advances the first token, whatever position you type.
- The game needs a Java 21 JDK (it uses `List.getFirst()`).

## Run it

```bash
javac -d out $(find src -name "*.java")
java -cp out Main
```

Choose `1` for you against one computer player, or `2` for four computer players, then enter the coordinates of the token to move when asked.

## Layout

```
src/
├── Main.java          entry point
├── Core/
│   ├── Game.java      turn loop, win check, (commented) ExpectiMinMax sketch
│   ├── Board.java     the 52-cell track and the four home paths
│   ├── Cell.java      one board cell: position, type, colour
│   ├── Token.java     token movement, entering the end zone
│   ├── Player.java    a player and their four tokens
│   └── Dice.java      six-sided die
└── Utilities/         Color, Direction and Type enums
```

## Where it could go next

1. Implement `computerMove()` with a depth-limited expectiminimax: max nodes for the computer's token choice, chance nodes averaging the six dice faces, and an evaluation function based on token progress, safety and captures.
2. Make token selection honour the position the player enters, and finish the end-zone entry.
3. Add unit tests for `Board` movement, captures and the end-zone rules.
