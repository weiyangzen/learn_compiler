# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDbgRecords.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDbgRecords.cpp`
Removes `DbgRecord`/`DbgVariableRecord` attachments stored on instructions rather than as standalone dbg intrinsics. The pass simply walks every instruction and erases records selected for removal via `make_early_inc_range`. Dependencies are `DebugProgramInstruction` and IR block/function iteration; integration role is to keep debug-info reduction working after LLVM’s move away from dbg intrinsics. Risk is low structurally, but semantics of source-level variable tracking are intentionally discarded.
