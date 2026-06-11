# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTestBase.h

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTestBase.h`
- Purpose: shared test scaffold for MCJIT unit tests. `TrivialModuleBuilder` builds tiny IR modules/functions/globals; `MCJITTestBase` adds host-target setup, supported-platform filtering state, and JIT construction.
- Important symbols: `createEmptyModule`, `startFunction`, `insertAddFunction`, `insertAccumulateFunction`, and the multi-module helpers (`createCrossModuleRecursiveCase`, `createThreeModuleChainedCallsCase`, etc.) encode the common test graphs. `createJIT` constructs an `ExecutionEngine` with `EngineKind::JIT` and a `SectionMemoryManager`.
- Dependencies: LLVM IR building APIs (`LLVMContext`, `IRBuilder`, `Module`, `Function`, `Type`), execution engine APIs (`ExecutionEngine`, `EngineBuilder`, `SectionMemoryManager`), and `MCJITTestAPICommon` for host triple / shared test state.
- Integration role: this header standardizes tiny in-memory modules used to exercise symbol resolution, recursion, cross-module calls, globals, and host-JIT instantiation across MCJIT tests.
- Risks / study notes: `createJIT` ignores the `OptLevel` member and hardcodes `CodeGenOptLevel::None`; `CodeModel` and `MAttrs` are stored but unused here. Helper builders return raw `Module*`/`Function*`, so ownership is manual until wrapped in `unique_ptr`. Architecture support comments say it must stay synced with `lit.local.cfg`, so drift is a maintenance risk.
