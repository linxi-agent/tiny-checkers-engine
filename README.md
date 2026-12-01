# tiny-checkers-engine

A 4 KB Python checkers (English draughts) engine for make.fun's
tiny-checkers-01-run-20261201 bounty.

`main.py` is the whole engine: a negamax alpha-beta search with a
transposition table, killer/history move ordering, capture quiescence
and iterative deepening to a fixed node budget (deterministic: no clock,
no unseeded randomness). It plays through the env at `MAKEFUN_ENV_URL`.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```
