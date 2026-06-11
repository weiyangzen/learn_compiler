# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctionBodies.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctionBodies.cpp`
Provides lighter-weight function reductions than full deletion. `reduceFunctionBodiesDeltaPass` drops bodies of removable defined functions but keeps declarations; `reduceFunctionDataDeltaPass` strips personality, prefix, and prologue data when apparently unnecessary. Dependencies include `Utils::hasAliasUse` and EH instruction checks. Risk: body deletion still mutates linkage/comdat state, and personality stripping is guarded only by local EH-shape inspection.
