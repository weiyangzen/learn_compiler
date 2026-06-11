# Research: sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-inl-test.cc

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-inl-test.cc`
Small inline-heavy C++ fixture including `dwarfdump-inl-test.h`. It defines `inlined_f()` calling `inlined_g()` and `main()` calling `inlined_f()`, serving as source for inlining/high-PC debug-info tests.
