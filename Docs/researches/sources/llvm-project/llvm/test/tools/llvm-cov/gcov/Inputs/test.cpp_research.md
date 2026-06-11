# Research: sources/llvm-project/llvm/test/tools/llvm-cov/gcov/Inputs/test.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/Inputs/test.cpp`
Moderately complex C++ gcov fixture with globals, a virtual method `A::B`, several helper functions, nested loops, a switch, and an enormous `uint64_t` loop. It generates rich gcov data across branches, calls, and dead code like the unreachable `return more_useless()`.
