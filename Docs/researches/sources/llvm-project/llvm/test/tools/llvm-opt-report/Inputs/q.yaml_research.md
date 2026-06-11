# Research: sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.yaml`
Purpose: remark fixture for `q.c`, showing inline of `foo` into both callers, full unroll of the fixed trip count, and vectorization misses due to call instructions. Important metadata are costs/thresholds and duplicate patterns for `quack`/`quack2`. Integration role is standard report input; risk is exact-metric drift if optimization heuristics change.
