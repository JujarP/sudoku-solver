# TODO

## Setup
- [ ] Create `.venv` and `requirements.txt` (only packages actually used)
- [ ] Turn off Copilot inline suggestions for this workspace
- [ ] Consider tracking or deleting the empty `!…/.gitkeep` rules in `.gitignore`

## Random grid (notebook → src)
- [ ] Guard: check *distinct* values (`set`), not `len(my_list)` (duplicates still hang)
- [ ] Decide `==` vs `>=` for values vs cells
- [ ] Let the error surface instead of catching and printing
- [ ] Use a `set` for the used values; rename `random_list` → `used`
- [ ] `range(grid_size)` instead of `range(1, grid_size+1, 1)`
- [ ] Move to `src/` as a function taking `values`, `grid_size` as arguments
- [ ] Replace `assert` with `if … raise ValueError`
- [ ] Test: valid input gives a correct grid; bad input raises

## Solver plan
- [ ] Rules class (pure): grid in → valid/invalid + which rule failed (rows/cols/boxes)
- [ ] Tests for the rules class
- [ ] Box DFS (3x3) as a class: optional per-cell forbidden values; generator yielding one solution at a time
- [ ] 9x9 DFS with backtracking. Open questions: what gets undone? How does a failed branch tell its caller to try the next candidate?
- [ ] Experiment: per-box DFS, count retries as row/column sharing increases
- [ ] ILP: binary x[r,c,d] (729 vars, 324 constraints) with PuLP or OR-Tools
- [ ] Optional: Dancing Links (exact cover)

## Later: ML
- [ ] Generate puzzles with the solver; keep only unique-solution ones
- [ ] Shuffle candidate order during generation
- [ ] Baselines: candidate elimination (ceiling), most-common candidate (floor)
- [ ] Metrics: per-cell accuracy + full-grid validity
- [ ] Start with 1 blank, then increase