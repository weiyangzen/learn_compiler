# Research: sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/scalable.c

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/scalable.c`
Purpose: source for scalable-vectorization remarks, using `#pragma clang loop vectorize_width(4, scalable)` over a `size_t` loop multiplying `B[i]` by `42.f`. Integration role is producing remarks with scalable vector factors (`vscale x 4`). Risk is pragma/loop-location coupling.
