# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVarInitializers.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVarInitializers.cpp`
Drops initializers from removable global variables and converts them to external declarations, also clearing comdat. Dependencies are basic `GlobalVariable`/`GlobalValue` setters. Integration role is “keep the symbol, remove the data payload.” Risk is ABI/semantic: externalizing formerly defined globals can change program behavior drastically, but that is acceptable for interestingness-preserving reduction.
