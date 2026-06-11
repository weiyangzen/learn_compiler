# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSpecialGlobals.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSpecialGlobals.cpp`
Deletes special intrinsic globals `llvm.used` and `llvm.compiler.used` outright when selected. It RAUWs uses to default values and erases the globals. Dependencies are only `Utils::getDefaultValue` and module global lookup. Risk is obvious: these globals affect symbol retention and linker behavior, so this is a semantics-heavy but structurally simple reduction.
