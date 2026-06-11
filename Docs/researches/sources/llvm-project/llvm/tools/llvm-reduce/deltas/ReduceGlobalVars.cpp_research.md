# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVars.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVars.cpp`
Implements full global-variable deletion except for `llvm.used` and `llvm.compiler.used`, which are always retained here. It computes keep/remove sets, updates used lists, RAUWs users to default values, and erases removable globals. Dependencies are `Utils::getDefaultValue` and `removeFromUsedLists`. Risk is that external metadata/list references must be kept consistent; this file handles the standard used lists explicitly.
