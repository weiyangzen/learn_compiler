# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceArguments.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceArguments.h`
Declares the argument-removal delta pass. Integration-wise it exposes one reducer callback for pass registration. Study note: behavior is more invasive than simple operand substitution because it mutates function signatures and callsites together.
