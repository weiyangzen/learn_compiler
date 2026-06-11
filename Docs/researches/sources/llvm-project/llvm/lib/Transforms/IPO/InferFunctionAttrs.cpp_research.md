# Research: sources/llvm-project/llvm/lib/Transforms/IPO/InferFunctionAttrs.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/InferFunctionAttrs.cpp`
- Purpose: infers attributes for function declarations purely from prototype/name information, mainly for libc/libfunc declarations and cross-pass consistency.
- Core logic is `inferAllPrototypeAttributes()`: iterate `Module::functions()`, skip definitions and `optnone`, then apply `inferNonMandatoryLibFuncAttrs()` unless `NoBuiltin` is present, plus `inferAttributesFromOthers()`.
- Dependencies: `TargetLibraryInfo` drives library-function knowledge; `BuildLibCalls.h` and `Local.h` provide the attribute inference helpers.
- Integration role: new-PM `InferFunctionAttrsPass::run()` pulls `TargetLibraryAnalysis` from the `FunctionAnalysisManagerModuleProxy` and preserves all analyses only when nothing changed.
- Risks/study notes: intentionally narrow scope. It does not inspect bodies, only declarations; changes can affect many downstream IPO decisions because inferred attributes are “fundamental” enough that the pass invalidates everything on success.
