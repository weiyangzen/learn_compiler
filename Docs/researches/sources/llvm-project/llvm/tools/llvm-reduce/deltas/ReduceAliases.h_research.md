# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAliases.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAliases.h`
Declares the alias and ifunc delta passes. Integration is straightforward: included by pass registration code elsewhere. Study note: the file groups both alias and ifunc reductions under one header because they act on related symbol constructs.
