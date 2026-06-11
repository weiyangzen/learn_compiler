# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceIRReferences.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceIRReferences.h`
Declares three MIR reducers for instruction-, block-, and function-level IR backreferences. Integration is as MIR pass entry points. Study note: these passes only make sense when `ReducerWorkItem::isMIR()` is true.
