# CubeSage — a Rubik's Cube solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/faris-ecohomes/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/faris-ecohomes/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A fast, short Rubik's Cube solver for the make.fun bounty
`rubiks-cube-solver-01-run-20261129`. One program answers a whole set of
10 scrambled 3x3x3 cubes: it reads `/input/<id>/cube.txt` (a 54-letter
facelet string in Kociemba order, faces U, R, F, D, L, B) and writes
`/output/<id>/solution.txt`, a short move string in the half-turn metric.

## Method

A two-phase search in the style of Kociemba, designed and written from
scratch for this entry. The cube is kept as cubies (corner/edge
permutation plus orientation) and described by six coordinates:

- **Phase 1** — corner twist (3^7), edge flip (2^11), UD-slice edge
  choice C(12,4). A state with all three at their solved values is in
  the subgroup H.
- **Phase 2** — corner permutation (8!), UD-edge permutation (8!), slice
  edge permutation (4!), using only U, U2, U', D, D2, D', R2, L2, F2, B2.

Every coordinate's move table and pruning table (exact BFS distance in
the projected space) is built at startup from the six quarter-turn cubie
tables, so the program ships no lookup data. Phase 1 is strengthened by
pairwise pruning tables (twist+slice, flip+slice) that dominate the
single-coordinate tables. Search is IDA* over a target total length:
phase 1 enumerates subgroup states in increasing depth, phase 2 finishes
each one, and the target is then lowered step by step while the node
budget allows. Subgroup states already tried are not retried at deeper
levels.

## Determinism and sandbox

The search is budgeted by node count, never by the clock, so two runs
produce byte-identical output. No network, no files outside `/input`,
`/output` and the program's own directory, no randomness, no wall-clock
reads. It runs as plain JavaScript under Node 22 (`node main.ts`) with
only Node's built-in modules.

## Practice results

On the kit's practice set: **662,198 / 1,000,000** (mean 19.5 moves;
house baseline two-phase 1.0.0 scores 564,967 on the same set). On 30
fresh random 16–18-move scrambles drawn with the kit's generator rule:
10/10 solved every batch, 657,513–680,884 points, ~7–10 s per set of 10.

## Usage

```
node main.ts [--input <dir>] [--output <dir>]
```

Defaults are `/input` and `/output`, as the grader mounts them.
