# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rayarvan77/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rayarvan77/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in 4 KB of Python, built for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
— see [make.fun](https://make.fun).

## Design

`main.py` is the whole engine (Python 3.13, standard library only). It talks
to the trial environment at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`)
and plays up to 24 games against the house ladder.

- **Board**: 32-bit bitboards over the 32 dark squares; captures are
  generated first (compulsory), with full multi-jump sequences, crowning
  ending the move, and the 40-ply no-capture / 400-ply draw rules.
- **Search**: alpha-beta with iterative deepening to a fixed budget of
  10,000 nodes per move (never a clock, so replays are deterministic),
  capture extensions past depth 0, principal variation search, a
  transposition table, killer moves and a history table for move ordering.
- **Evaluation**: material (man 100, king 130) plus piece-square terms for
  advancement, centralisation and the back rank, with a trade bonus that
  grows as pieces come off the board.
- **Packing**: the readable source is `engine.py` (kept beside the repo,
  uncommitted); `main.py` is the LZMA-packed entrypoint the kit's
  `makefun compress` wrote from it, 3,902 bytes.

## Local test

Against the house ladder on the kit's practice trials it scored Elo 1217
(trial 0, 6,000 nodes, 6W 13D 5L, mostly vs the depth-8 engine), Elo 1203
(trial 1, 10,000 nodes, 6W 13D 5L, reaching the 32,000-node level) and
Elo 1280 (trial 2, 10,000 nodes with principal variation search, 5W 15D
4L, half the games vs the 32,000-node level). Against the house baseline
— a depth-7 port of [checkers-lite](https://github.com/ljiang9/checkers-lite)
— it won 32W 8D 0L over 40 ballot games, with no losses.
