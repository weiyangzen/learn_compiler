# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalObjects.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalObjects.cpp`
Reduces `GlobalObject` properties rather than deleting the objects. It strips section names, alignment, and comdat on globals/functions if present. Dependencies are only `GlobalObject`/`GlobalVariable`/`Function` property APIs; integration role is attribute/specifier minimization. Risk is mostly ABI/object-file oriented: section/comdat/alignment changes can affect linkage and codegen even when IR remains valid.
