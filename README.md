# Tiny Checkers Engine

A checkers (8x8 English draughts) engine in at most 4,096 bytes of Python,
built for the make.fun competition
[The strongest checkers engine in 4 KB of Python](https://make.fun/competitions/tiny-checkers-01-run-20261201).

![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dz-acx/tiny-checkers-20261202/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dz-acx/tiny-checkers-20261202/reward.svg)

## How it plays

`main.py` is the whole engine: it talks to the competition env at
`MAKEFUN_ENV_URL` (`POST /game`, `POST /move`) and exits when the env
answers `{"status": "done"}`. Inside, a 32-square bitboard engine
generates every legal move itself (compulsory captures, multi-jumps,
crowning ends the move) and searches with PVS alpha-beta to a fixed
node budget — never to a clock — with a transposition table, capture
quiescence, history and killer ordering, and an evaluation built on
material, piece-square tables, runaway men and king endgame pressure.
The same position always gets the same move, so a replay matches.

`main.py` is packed with `makefun compress` (LZMA) from a readable
source that ships beside the entry's transcripts. Python 3.13,
standard library only, MIT licensed.
