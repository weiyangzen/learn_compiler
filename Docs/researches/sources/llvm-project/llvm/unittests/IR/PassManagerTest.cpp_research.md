# Research: sources/llvm-project/llvm/unittests/IR/PassManagerTest.cpp

Source group: `group-007250-a2196c622774`
Grouped report: `Docs/researches/groups/group-007250-a2196c622774_research.md`

## `sources/llvm-project/llvm/unittests/IR/PassManagerTest.cpp`
Purpose: validates core new-pass-manager semantics: `PreservedAnalyses`, analysis caching and invalidation, cross-IR proxies, customized pass-manager signatures, indirect dependency invalidation, and CFG checking instrumentation.

Important symbols/configuration:
- `TestFunctionAnalysis` / `TestModuleAnalysis` are simple counted analyses with explicit `invalidate()` logic using `PA.getChecker<...>()`.
- `TestFunctionPass`, `TestModulePass`, `TestPreservingModulePass`, and `TestInvalidationFunctionPass` probe caching, preservation, and selective invalidation.
- `CustomizedAnalysisManager` / `CustomizedPassManager` prove that the generic PM supports extra runtime arguments.
- `TestIndirectFunctionAnalysis` and `TestDoublyIndirectFunctionAnalysis` model transitive invalidation through cached analysis dependencies and `ModuleAnalysisManagerFunctionProxy`.
- CFG checker tests use `StandardInstrumentations`, `SimplifyCFGPass`, and custom wrapper/invalidating passes to verify instrumentation-driven CFG consistency checking.

Dependencies:
- Core IR PM headers plus `PassManagerImpl`, `StandardInstrumentations`, `SimplifyCFG`, dominator/assumption/TTI analyses.
- `parseAssemblyString` is used repeatedly to synthesize exact IR cases.

Integration role:
- This is a behavioral contract test suite for the generic IR pass manager and analysis manager APIs used throughout LLVM.
- Confirms that adaptors (`createModuleToFunctionPassAdaptor`) preserve/invalidate caches as intended and that manual invalidation paths interact correctly with instrumentation.

Risks:
- Counter-based expectations are tightly coupled to current invalidation policy; subtle PM changes can cascade into many failures.
- `OnlyUseCachedResults` intentionally exercises unsafe-looking cache access patterns via `MAM.getCachedResult`; comments note proxy/assert constraints.
- `#ifdef EXPENSIVE_CHECKS` death tests only protect invariants when expensive checking is enabled, so some regressions may hide in cheaper configs.

Study notes:
- The `Basic` and `IndirectAnalysisInvalidation` tests are the best compact examples of LLVM’s cache invalidation model.
- The CFG-checker wrapper test shows how a pass manager should wrap another pass manager while keeping instrumentation and invalidation coherent.
