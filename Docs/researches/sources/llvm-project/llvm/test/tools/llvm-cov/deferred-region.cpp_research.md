# Research: sources/llvm-project/llvm/test/tools/llvm-cov/deferred-region.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/deferred-region.cpp`
Control-flow-heavy coverage test for deferred region markers: early returns, `for`/`while` loops, breaks, continues, throws, gotos, and `if/else`. The paired `MARKER` expectations make this effectively a spec for how llvm-cov dumps region highlights.
