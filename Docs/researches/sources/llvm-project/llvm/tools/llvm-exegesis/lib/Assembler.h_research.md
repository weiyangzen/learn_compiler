# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Assembler.h

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Assembler.h`
- Purpose: public declarations for snippet assembly/JIT support in llvm-exegesis.
- Important symbols: `getFunctionReservedRegs()`, `BasicBlockFiller`, `FunctionFiller`, `FillFunction`, `assembleToStream()`, object helpers, `ExecutableFunction`, `getBenchmarkFunctionBytes()`, and `createVoidVoidPtrMachineFunction()`.
- Dependencies/integration: used by benchmark generation/execution code; exposes machine-function level construction utilities to the rest of exegesis.
- Risks/study notes: `assembleToStream()` signature includes benchmark-key/memory-setup knobs, so callers must supply consistent live-ins and initialization state.
