# Research: sources/llvm-project/llvm/lib/Transforms/IPO/Instrumentor.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/Instrumentor.cpp`
- Purpose: implements a configurable instrumentation framework that can inject runtime hooks at module/global/function/instruction locations based on `InstrumentationConfig`.
- `InstrumentorImpl` is the execution core. It filters by target/function/global, precomputes enabled instruction-opportunity maps (`InstChoicesPRE/POST`), walks functions in reverse postorder, and runs `InstrumentationOpportunity::instrument()` callbacks with an `InstrumentorIRBuilderTy`.
- Important configuration entry points are CLI options `instrumentor-write-config-file`, `instrumentor-read-config-files`, and `instrumentor-read-config-paths-file`. `InstrumentorPass::run()` can either use caller-supplied config/builder or config-file-driven initialization.
- Major utility mechanisms: `ensureDbgLoc()` repairs missing debug locations for inserted IR; `tryToCast()` converts runtime arguments/results across LLVM types; `IRTCallDescription` synthesizes runtime call signatures, supports direct vs indirect argument passing, and handles replaceable arguments.
- The file also defines many built-in instrumentation opportunities: `FunctionIO`, `ModuleIO`, `GlobalVarIO`, `AllocaIO`, `LoadIO`, `StoreIO`, `UnreachableIO`. Each `init()` selects exposed properties and whether they are replaceable.
- Integration role: the pass instruments module constructors/destructors for module/global hooks, regular functions for function/instruction hooks, optionally writes JSON config and C stub runtime, and verifies the module before returning preservation.
- Dependencies: `InstrumentorConfigFile.h`, `InstrumentorStubPrinter.h`, `InstrumentorUtils.h`, IR builder/data layout APIs, VFS/IRReader/Verifier, and LLVM diagnostics.
- Risks/study notes: this is a meta-framework, so the complexity is in replacement semantics. High-risk areas are `GlobalVarIO::setAddress()` rewriting constant-expression users, indirect argument packing/unpacking, and making sure inserted instrumentation does not recursively instrument itself (`IIRB.NewInsts`, `Epoch`).
