# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOCtxProfLowering.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOCtxProfLowering.cpp`
- Purpose: lowers contextual instrumentation intrinsics into runtime calls/TLS traffic for compiler-rt context profiling. It turns `llvm.instrprof.increment`/`callsite` into explicit context-object counter updates and callsite bookkeeping.
- Important configuration: `-profile-context-root` lists root function names; `isCtxIRPGOInstrEnabled()` is simply `!ContextRoots.empty()`. Roots with `musttail` or non-returning behavior are rejected or specially marked unsupported.
- Important symbols: `CtxInstrumentationLowerer`, `getNumCountersAndCallsites`, compiler-rt API names (`__llvm_ctx_profile_start_context`, `...get_context`, `...release_context`, plus two TLS globals). `FunctionDataTy`/`ContextNodeTy` mirror runtime layouts from `CtxInstrProfiling.h`.
- Dependencies/integration: uses `OptimizationRemarkEmitter` for remarks, `AssignGUIDPass::getGUID` for stable function IDs, and constructs/destroys per-function context state around function entry/return. It also provides `NoinlineNonPrevailing`, which forces weak-for-linker functions to `noinline`.
- Risks/limitations: runtime ABI/layout coupling is strict; scratch-context encoding depends on pointer LSB tagging; missing return sites trigger errors; `musttail` sharply constrains instrumentation because context release cannot be inserted after tail calls.
- Study notes: entry lowering decides between `StartCtx` for roots and `GetCtx` for normal callees, then all later intrinsic lowering is just indexed loads/stores into the derived context layout and TLS slots.
