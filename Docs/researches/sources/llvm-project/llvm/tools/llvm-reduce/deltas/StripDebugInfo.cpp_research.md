# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/StripDebugInfo.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/StripDebugInfo.cpp`
Whole-module debug-info stripper. It checks for named metadata starting with `llvm.dbg.` and, if selected, calls `StripDebugInfo(Program)`. Dependencies are LLVM debug-info utilities. Risk is all-or-nothing loss of debug info; compared with other debug passes, this is the bluntest option.
