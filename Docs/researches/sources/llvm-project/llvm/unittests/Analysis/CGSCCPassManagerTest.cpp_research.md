# Research: sources/llvm-project/llvm/unittests/Analysis/CGSCCPassManagerTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/CGSCCPassManagerTest.cpp`
Purpose: exhaustive unit coverage for LLVM’s new-pass-manager CGSCC layer, especially analysis preservation/invalidation across `Module`, `LazyCallGraph::SCC`, and `Function` scopes, plus call-graph update helpers.

- Important symbols: custom analyses `TestModuleAnalysis`, `TestSCCAnalysis`, `TestFunctionAnalysis`, immutable variant `TestImmutableFunctionAnalysis`; lambda pass wrappers `LambdaModulePass`, `LambdaSCCPass`, `LambdaFunctionPass`; dependency-caching analyses `TestIndirectSCCAnalysis`, `TestDoublyIndirectSCCAnalysis`, `TestIndirectFunctionAnalysis`.
- Configuration/setup: fixture builds a synthetic module with SCCs `(f)`, `(g)`, `(h3,h1,h2)`, `(x)` and registers `TargetLibraryAnalysis`, `LazyCallGraphAnalysis`, pass instrumentation, and all cross-register proxies among `MAM`, `CGAM`, and `FAM`.
- Dependencies: `CGSCCPassManager`, `LazyCallGraph`, `PassManager`, `PassInstrumentation`, `CallGraphUpdater`, `updateCGAndAnalysisManagerForFunctionPass`, `updateCGAndAnalysisManagerForCGSCCPass`, plus IR mutation utilities (`CallInst`, `CastInst`, `ReturnInst`).
- Integration role: documents expected contracts for analysis caching, proxy preservation, outer-analysis invalidation registration, and CG mutation protocols when SCC/function passes rewrite calls or add/remove functions.
- Risks: tests intentionally bypass proper proxy access in some places by using `MAM.getCachedResult` directly because stateful outer-analysis queries through proxies assert; this is test-only but important when studying real pass code. Name-based SCC assertions like `C.getName() == "(g)"` are brittle if formatting changes.
- Study notes: the negative `#ifndef NDEBUG` tests are especially valuable for invariants: new call edges must be modeled before `updateCGAndAnalysisManagerForFunctionPass`, newly created functions must already have call-graph nodes if required, and `CallGraphUpdater` is the supported path for outlining/replacing/removing functions.
