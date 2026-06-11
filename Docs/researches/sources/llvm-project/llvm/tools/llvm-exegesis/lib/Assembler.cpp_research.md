# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Assembler.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Assembler.cpp`
- Purpose: builds executable benchmark snippets by constructing a temporary `MachineFunction`, filling setup/measurement code, running codegen passes, emitting an object, and optionally JIT-loading it.
- Important symbols: `generateSnippetSetupCode()` loads register and memory setup based on `BenchmarkKey`; `BasicBlockFiller`/`FunctionFiller` translate `MCInst` into `MachineInstr`; `assembleToStream()` creates module/MF state, applies target-specific and mandatory passes (`postrapseudos`, `prologepilog`), and emits an object file; `ExecutableFunction::create()` loads the object into ORC JIT and exposes callable bytes; `getBenchmarkFunctionBytes()` extracts the single benchmark function body from an object.
- Dependencies/integration: deep integration with LLVM codegen, GlobalISel, pass manager, ORC JIT, object parsing, target-specific `ExegesisTarget`, and optional Linux/perf support.
- Risks/study notes: assumes a single generated function named `foo` with predictable layout; memory-setup flow depends on platform features and live-ins; disabling liveness tracking when setup is incomplete trades correctness for progress.
