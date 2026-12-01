# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/daivekn/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/daivekn/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
entered in the [make.fun tiny checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).
It plays the house ladder through the contest env at `MAKEFUN_ENV_URL`.

`main.py` is the whole engine: a zlib-packed payload that unpacks to a
bitboard alpha-beta search with a transposition table, killer/history move
ordering, capture quiescence, and a fixed node budget per move (never a
clock), so every trial replays move for move. Python 3.13 standard library
only; it reads no other file.

## Run

The contest env serves the games; the engine just needs its URL:

```
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

MIT licensed; see LICENSE.
