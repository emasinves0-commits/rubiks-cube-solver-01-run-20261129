# Rubik's Cube Solver

[![make.fun bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/emasinves0-commits/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/emasinves0-commits/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

An entry for the make.fun [Build the best Rubik's Cube solver](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) bounty.

## What it does

One program (`main.ts`, Node 22, no dependencies) answers all 10 cubes of a set in a single run, writing `/output/<id>/solution.txt` for each. Every solution is verified by replay before it is written, and the whole run is deterministic: all budgets are counted in search nodes, never wall-clock time, so two executions write the same bytes.

## The solver

Herbert Kociemba's two-phase algorithm (as cubejs 1.3.2 implements it), run **multi-orientation**:

- All **24 rotations** of the cube, each in both the forward and the **inverse** direction (solving the inverse cube and inverting the moves), giving 48 search variants per cube.
- A **ratchet**: once a variant finds a solution of length L, every later variant only searches for solutions shorter than L, so the node budget concentrates on beating the incumbent instead of re-finding it.
- A **global node budget** shared across the set, with each cube taking a fair share of what is left — unused budget rolls forward to the harder cubes.
- **Fast table build**: the pruning tables are built by queue BFS instead of a level-by-level scan (identical distances, about 5× faster to build), which leaves more of the 60-second wall for searching.

The two-phase core (coordinates, move tables, pruning tables, search) is adapted from the kit's own two-phase 1.0.0 baseline and from cubejs (both MIT — see NOTICE). The multi-orientation search, ratchet, mirror check and driver are original to this entry.

## Verified results (practice set, real scorer)

| instance | moves | par | points |
|----------|------:|----:|-------:|
| i001 | 16 | 14 | 812.5 |
| i002 | 19 | 15 | 698.6 |
| i003 | 18 | 14 | 684.0 |
| i004 | 20 | 14 | 592.0 |
| i005 | 18 | 16 | 832.1 |
| i006 | 19 | 14 | 634.3 |
| i007 | 20 | 14 | 592.0 |
| i008 | 19 | 15 | 698.6 |
| i009 | 20 | 16 | 712.0 |
| i010 | 17 | 15 | 822.8 |

**Practice score: 707,897 / 1,000,000** (house baseline two-phase 1.0.0: 564,967). All 10 instances answered, `passed: 1`. Runtime on the practice set: ~31 s of the 60 s wall. Two runs produce byte-identical outputs.

## What was tried and ruled out

- **Optimal IDA\*** with small-coordinate heuristics (twist/flip/slice/corner-perm distances): the heuristic only reaches 4–7 while the optimum is 15–17, so the search burns 20M nodes and stalls at bound 10. Ruled out by measurement, not assumption.
- **Phase-1 pruning-table heuristic for IDA\***: the phase-1 distance is only 7–8 on these cubes, so the gap to the optimum is still ~8 moves — IDA\* cannot close it.
- **Suffix / segment refinement** (re-solving suffixes and short segments of a found solution with the same solver): 0 moves shaved across all 10 cubes in 10 s — the base solutions are already locally optimal for this solver.
- **Mirror (reflection) variants**: a reflected cube is a genuinely new search direction, and the mapping was verified (round-trip + solve-and-map-back on all 10 cubes), but the mirror finds nothing shorter than the rotations on any cube — the combined best is identical. Not included; it would only double the runtime.
- **Move ordering** in the two-phase search: identical results at large budgets, 5.6× slower per node. Not used.

The 707,897 above is the two-phase optimum over all 48 rotation/inverse variants (and the mirror variants agree) on the practice set.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see LICENSE. The two-phase core and cubie model are adapted from cubejs 1.3.2 (MIT) and make.fun's two-phase 1.0.0 baseline (MIT); see NOTICE for the copyright lines.
