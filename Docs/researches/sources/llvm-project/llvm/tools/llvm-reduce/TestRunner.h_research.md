# Research: sources/llvm-project/llvm/tools/llvm-reduce/TestRunner.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/TestRunner.h`
Holds immutable test command setup and mutable ownership of the current best `ReducerWorkItem`. Key fields are `Program`, `TM`, `InputIsBitcode`, and `EmitBitcode`; `getTargetMachine()` matters because MIR cloning/reduction requires target-specific state. Integration role is orchestration glue between `llvm-reduce.cpp`, `ReducerWorkItem`, and `runDeltaPass`. Study note: this class is stateful and reduction replaces `Program` in place via `setProgram`.
