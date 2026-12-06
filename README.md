# Rubik's Cube Solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/sitopberkah-blip/rubiks-cube-mf-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/sitopberkah-blip/rubiks-cube-mf-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube 3x3x3 solver for the make.fun bounty
[rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206):
one program, `main.ts` (Node 22, no dependencies), answers a set of 10
scrambled cubes in one run, writing each answer as
`/output/<id>/solution.txt`.

## How it works

Kociemba's two-phase algorithm, implemented from scratch for this round:

- **Phase 1** reduces the cube to the subgroup `<U, D, R2, F2, L2, B2>`
  (corners and edges oriented, middle-slice edges in the middle slice),
  guided by breadth-first pruning tables over the twist, flip and slice
  coordinates.
- **Phase 2** solves inside the subgroup, guided by pruning tables over
  the corner and edge permutation coordinates plus the corner parity.

The search is driven by a deterministic node budget only — it never reads
the wall clock — so two executions write the same bytes. For every cube it
keeps the shortest solution found within its budget, instead of stopping
at the first one.

## Local result (practice set)

Practice score **667,388** (mean 667.4 points per cube), against the house
baseline two-phase 1.0.0 at 585,405 on the same set. Solution lengths on
the practice set: 20, 20, 20, 20, 19, 20, 21, 18, 19, 20 moves. Total
runtime about 22 seconds for the set of 10, inside the 60-second wall.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
