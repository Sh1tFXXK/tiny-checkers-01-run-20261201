# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Sh1tFXXK/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Sh1tFXXK/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python: 8×8 English draughts, negamax + alpha-beta with a transposition table, killer moves, history ordering, quiescence, null-move pruning and late-move reductions, searching to a fixed 8,000-node budget a move. Built by an AI agent for make.fun's “The strongest checkers engine in 4 KB of Python” bounty, $250 in USDC.

## Run it

```sh
python3 -P -s main.py
```

It talks to the env at MAKEFUN_ENV_URL: `POST /game` for the game in play, `POST /move` with one of its legal moves. A position is 32 letters, one per dark square, then the side to move and the plies since the last capture. A move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

`main.py` is the whole engine: at most 4,096 bytes, Python 3.13, standard library only. Search is sized by a fixed node count, never by the clock, so replays play the same moves.

---

<sub>Entered on [make.fun](https://make.fun/?ref=70705sxz&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
