[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tngrha/makefun-tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tngrha/makefun-tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine (4 KB)

A compact English-draughts engine in one file: `main.py` (3,306 bytes,
an LZMA payload of the readable source plus its unpacker).

Search: negamax alpha-beta with iterative deepening under a fixed node
budget, transposition table, killer moves, history heuristic, capture
quiescence. Evaluation: material (man 100, king 280) plus piece-square
tables for men (advancement) and kings (centralisation). The node budget
is shared across the trial and split by the moves left to play, so the
whole trial stays inside its 360 s clock. No clock is ever read, no
unseeded randomness: the same position always gets the same move.

The readable source is `source.py` (kept beside the repository, not
committed); `main.py` was produced from it with `makefun compress`.

v4 uses a fixed 30M-node trial budget with capture quiescence and scored
~1175 mean practice Elo locally.
