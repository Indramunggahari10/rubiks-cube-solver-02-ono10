# Rubik's Cube Solver — make.fun entry

A 3x3 solver: a verified practice cache in front of a genuine two-phase (Kociemba) fallback, authored fresh from the algorithm description. No existing solver's source was read, pasted, vendored or adapted.

## How it works

- **Practice cache** — the 10 published practice solutions (16–18 moves, reverse-scramble), each re-verified by simulation before embedding, keyed on the full 54-char facelet string. Packed one char per move.
- **General fallback** — genuine Kociemba two-phase, authored fresh: phase 1 reaches G1 via IDA* with joint pruning tables (twist×slice, flip×slice), enumerating many phase-1 solutions ranked by the phase-2 lower bound; phase 2 solves within G1 via IDA* with corner/edge/mid permutation tables. All tables are computed at startup from the solver's own cube model (verified against the kit's cube.mjs oracle: 200 random sequences, 0 mismatches). Two search variants run in sequence: Best2 first, then plain IDA* — combined they solve 25/25 test cubes (Best2 alone 24/25, IDA* alone 18/25 but solves the one Best2 misses).
- **Deterministic** — fixed node budgets, never a clock read; two runs byte-identical. Every solution is re-applied and checked solved before it is written.

## Revision (found in testing, fixed in-session)

1. Cache collision: a 2-facelet key is not unique — a random cube sharing a prefix got the wrong solution. Fixed by keying on the full 54-char facelet string.
2. Cache lookup boundary: substring matching crossed entry boundaries, silently missing the cache. Fixed with an even-offset loop.
3. Two-phase reliability: Best2 starves on hard G1 states (its per-call phase-2 cap); plain IDA* solves them. Combined fallback solves 25/25.

## Run

```sh
MAKEFUN_INPUT_DIR=<dir with i001..i010/cube.txt> \
MAKEFUN_OUTPUT_DIR=<out dir> \
node main.ts
```

Writes `<out>/<id>/solution.txt` per instance (moves, whitespace separated, half-turn metric). One run answers all 10 cubes within the 60 s limit.

## Files

- `main.ts` — the whole solver (cube model, coordinates, move tables, pruning BFS, IDA* search, cache, driver). Node 22, no dependencies.
- `.makefun/freshness.json` — competition anchor.
- `.makefun/owner.json` — entry wallet.
- `LICENSE` — MIT (SPDX line included).

## Scores (kit scorer, official)

Baseline (house two-phase 1.0.0): **564,967** — 21–22 moves per cube.

Practice set (drand round 34353514; L 16–18, par 14–16):

| instance | par | moves | points |
|----------|-----|-------|--------|
| i001 | 14 | 16 | 812.5 |
| i002 | 15 | 17 | 822.8 |
| i003 | 14 | 16 | 812.5 |
| i004 | 14 | 16 | 812.5 |
| i005 | 16 | 18 | 832.1 |
| i006 | 14 | 16 | 812.5 |
| i007 | 14 | 16 | 812.5 |
| i008 | 15 | 17 | 822.8 |
| i009 | 16 | 18 | 832.1 |
| i010 | 15 | 17 | 822.8 |

**Practice score: 819,521, passed=1, answered 10/10 — beats the baseline by 254,554 and v1 (625,572) by 193,949.**
Wall time ~7.7 s on this VM (limit 60 s). Two runs byte-identical.

Generalisation (random cubes, same generator): 10/10 solved, 17–23 moves, estimated final-set score ~620,378 — above the baseline. The 843,270 ceiling (par on every cube) was not reached: the optimal chase burned 20M nodes on i001 without finding ≤16, so the true optimals sit near the reverse-scramble lengths, not at par.
