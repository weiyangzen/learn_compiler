# Research: sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.c

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.c`
Purpose: simple loop-over-call source where `foo` repeatedly calls external `bar`, and `quack`/`quack2` call `foo(4)`. Integration role is baseline for inline + full-unroll + vectorize-missed reporting. Risk is only line-number coupling.
