# Research: sources/llvm-project/llvm/test/DebugInfo/Inputs/cross-cu-inlining.c

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/cross-cu-inlining.c`
Two-mode source (`A_C`/`B_C`) used to create cross-CU inlining fixtures. Purpose is simple: one CU defines `main` and an extern, the other provides an `always_inline` definition of `func`; build comments describe the intended link/inline pipeline.
