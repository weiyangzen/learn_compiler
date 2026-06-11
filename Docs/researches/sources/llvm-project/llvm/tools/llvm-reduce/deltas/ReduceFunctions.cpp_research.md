# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctions.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctions.cpp`
Implements full function removal. It batches removable functions into `FuncsToRemove`, removes them from `llvm.used`-style lists, drops references first, then RAUWs remaining uses to default values before erasing. Dependencies are `Utils::hasAliasUse`, `removeFromUsedLists`, and cloning utilities. Risk: deletion intentionally skips aliased functions and most live intrinsics, but remaining semantic fallout is broad by design.
