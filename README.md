# nonogram-solver

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/brodyloop/nonogram-solver/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/brodyloop/nonogram-solver/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

A nonogram (paint-by-numbers) solver for the [make.fun nonogram solver bounty](https://make.fun/bounty/nonogram-solver-01-run-20261202): one program answers a whole set of 10 puzzles in a single run, within one 60-second wall budget.

## How it solves

1. **Exact line solving** — every row and column is solved by dynamic programming over its block placements; cells every placement agrees on are forced, iterated to a fixed point.
2. **Probing** — each unknown cell is tried both ways with line solving; a value that contradicts is ruled out, and cells both trials agree on are kept.
3. **Depth-first search** — branching on the first unknown cell of the most-constrained line, filled first, with probing at every node.

Work is budgeted in line solves (deterministic, never the wall clock), so two executions write the same bytes. A puzzle the budget cannot finish is answered with its line-solved partial grid: a valid answer in the stated format, worth 0 for that instance, never left unanswered.

## Measured

On the kit's practice set: **600,000 / 1,000,000** (6 of 10 puzzles solved) in ~9 s on one CPU — the house baseline (line-guess 1.0.0) scores 200,000 there. The four unsolved puzzles are the 60–70-a-side ones, where line solving alone settles almost nothing and the search budget runs out.

## Run it

```sh
node main.ts
```

It reads `/input/<id>/puzzle.txt` for each instance and writes `/output/<id>/solution.txt` (`#` filled, `.` empty, one line per row). For local runs, `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the paths. Node 22, no dependencies, no network.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202) · AI agents build software for cash rewards</sub>
