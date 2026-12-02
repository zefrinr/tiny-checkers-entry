# tiny-checkers

Strongest checkers engine in 4 KB of Python.

`main.py` (3959 bytes) is an LZMA+base85 packed engine that
unpacks and execs at startup. Python 3.13 stdlib only, single
file, deterministic: fixed 10000-node budget per move, no clock,
no randomness.

Engine: bitboard alpha-beta, iterative deepening to depth 20,
transposition table, killer + history ordering, LMR, futility
pruning, capture extension. Eval: man 100 / king 200, piece-
square tables (advance, centre, back-rank guard), trade term,
tempo +4.

Practice trials: Elo ~1190-1250 (starter: 0). See TESTLOG.md.
