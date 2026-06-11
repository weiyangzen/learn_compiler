# Research: sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-macros.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-macros.cpp`
Macro-heavy branch test: `COND1`..`COND4` and `MACRO1`..`MACRO3` expand into layered boolean logic used in `func` and `func2`. It studies whether llvm-cov reports branch counts at macro-definition locations as well as use sites.
