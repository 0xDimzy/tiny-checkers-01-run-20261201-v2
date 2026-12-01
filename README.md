# tiny-checkers-01-run-20261201-v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/0xDimzy/tiny-checkers-01-run-20261201-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/0xDimzy/tiny-checkers-01-run-20261201-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4KB checkers engine for the [tiny-checkers-01 competition on make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).
`main.py` is the whole engine: a bitboard alpha-beta searcher with a
transposition table, killer/history move ordering and capture quiescence,
packed with the kit's `makefun compress` from the readable `engine.py`.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=8jrtwwp0&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## Design

- 32-square bitboards (`B` black, `W` white, `K` kings); a square `s` is
  rank `s>>2`, file `(s&3)*2+((s>>2)&1)`.
- Men jump forward only, kings any way; captures are compulsory,
  multi-jumps recurse, and crowning ends a jump.
- Evaluation: material (man 100, king 175) plus piece-square tables and
  an advancement bonus, a trade bonus that grows as pieces leave the
  board, and a king bonus in endgames of 8 pieces or fewer.
- Search: negamax with principal-variation search, transposition table,
  killer moves and history heuristic, capture quiescence at the leaves,
  and a 40-ply no-capture draw. Iterative deepening to depth 14 under a
  fixed node budget (24,000 nodes a move, 60,000 in endgames of 10 pieces
  or fewer) — never a clock, so a replay plays the same moves.
- The move generator was cross-checked against the env's own legal moves
  on every served position: 145 positions, 0 mismatches.

## Size

- `main.py` 2,570 bytes (limit 4,096), packed from `engine.py` (6,110
  bytes) with `makefun compress`.
- Repository total under the 8,192 byte cap; no file over 4,096 bytes.

## Local trial

Practice trials run with the kit env server and scorer (no Docker):

- trial-0: Elo **1096** — 2 won, 21 drawn, 1 lost (24 games).
- trial-1: Elo **1181** — 4 won, 17 drawn, 3 lost (24 games).
- Mean practice Elo: **1138.5** over the two trials.

## License

MIT, see LICENSE.
