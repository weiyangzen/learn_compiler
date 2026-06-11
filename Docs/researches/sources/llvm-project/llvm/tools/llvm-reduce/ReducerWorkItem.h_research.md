# Research: sources/llvm-project/llvm/tools/llvm-reduce/ReducerWorkItem.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/ReducerWorkItem.h`
Public data model for a reducible work item: shared IR module, optional `BitcodeLTOInfo`, optional MIR state, plus APIs for verification, cloning, serialization, and complexity scoring. `isMIR()` is the key mode switch used by callers, and `getComplexityScore()` routes to IR vs MIR metrics. Integration role is simple but central: almost every delta pass and the `TestRunner` accept a `ReducerWorkItem &`. Risk is that members are largely public and mode is represented implicitly by `MMI != nullptr`, so invariants are convention-based rather than strongly encoded.
