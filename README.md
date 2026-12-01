# Tiny Checkers v7 — the strongest checkers engine in 4 KB of Python

One file, `main.py` (3,378 bytes, zlib-packed, stdlib only): alpha-beta +
PVS + transposition table + killer/history ordering + capture-extension
quiescence + iterative deepening on a fixed node budget (5,000 nodes/move,
8,500 in the endgame with 9 or fewer pieces). Evaluation: material (man 100,
king 130) + piece-square + trade bonus. No clock, no randomness: every move
is a pure function of position + trial seed, so live and replay agree.

Verification (all self-checked, hand-added):
- Perft from the start: 7, 49, 302, 1,469, 7,361 (depths 1-5); 7+49+302+1,469+7,361 = 9,188.
- Practice Elo (kit trials, 24 games each): final artifact trial-0 1,148
  (7W/12D/5L); readable v7 source trial-0 1,130, trial-1 1,172, mean 1,151.
  Trial clock used 189-227s of 360s.
- Determinism replay: 1,200/1,200 moves identical (final artifact), plus
  1,203/1,203 and 1,208/1,208 on the readable v7 source.
- Duelled drafts v1-v7 (10 drafts built, 7 trialled on practice); v7 won on
  mean practice Elo.

## Run

`python3 -P -s main.py` with `MAKEFUN_ENV_URL` set to the env; it plays
every game of the trial through POST /game, /move and exits at "done".
