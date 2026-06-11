# Research: sources/llvm-project/llvm/test/tools/llvm-cov/combine_expansions.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/combine_expansions.cpp`
Macro-expansion coverage test where `DO_SOMETHING` nests `SIMPLE_OP`, and `main` invokes it twice. It checks that repeated expansions are combined cleanly in `llvm-cov show`.
