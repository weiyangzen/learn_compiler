# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalValues.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalValues.cpp`
Normalizes `GlobalValue` linkage/specifier state toward simpler defaults. It can clear explicit `dso_local`, non-default visibility, unnamed address, DLL storage class, thread-local storage, non-external linkage, plus some `GlobalVariable`-specific flags like `externally_initialized` and code model. Dependencies are `GlobalValue` APIs; integration role is broad symbol-ABI simplification. Risk: `dso_local` and linkage adjustments interact subtly, which is why the code explicitly re-evaluates implicit DSO-local behavior after mutation.
