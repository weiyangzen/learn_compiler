# Research: sources/llvm-project/llvm/unittests/Analysis/LoopInfoTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/LoopInfoTest.cpp`
- Purpose: broad regression and behavior coverage for `llvm::LoopInfo`, especially loop metadata IDs, preorder traversal order, canonical loop bound extraction, guard detection, rotation status, auxiliary IV classification, exit-block queries, and LCSSA/token handling.
- Important symbols: `runWithLoopInfo`, `runWithLoopInfoPlus`, and `makeLLVMModule` are local harness helpers; most assertions target `Loop::getLoopID`, `setLoopID`, `getBounds(SE)`, `getInductionVariable(SE)`, `getLoopGuardBranch`, `isGuarded`, `isRotatedForm`, `isLoopSimplifyForm`, `isAuxiliaryInductionVariable`, `getUniqueExitBlocks`, `getUniqueNonLatchExitBlocks`, and `isLCSSAForm`.
- Dependencies/configuration: builds IR snippets with `parseAssemblyString`; analyses are constructed explicitly from `DominatorTree`, `LoopInfo`, `AssumptionCache`, `TargetLibraryInfo`, and `ScalarEvolution`. Tests use raw IR metadata like `!llvm.loop`, `!memprof`, and token-typed statepoint intrinsics where needed.
- Integration role: this file documents the contract between loop structure recovery and later analyses/passes that depend on normalized loop bounds, guard recognition, induction-variable discovery, and exit classification.
- Risks: many tests assume block order by incrementing `Function::iterator`; that is stable for parsed IR here but brittle if snippets are edited. Coverage is mostly happy-path/recognition logic; it does not exercise transformation passes that consume these results.
- Study notes: the guarded-loop cluster is especially useful for understanding which syntactic variants still canonicalize to the same `LoopBounds`; compare inverse guards/latches, `icmp ne`, unsigned predicates, decreasing loops, non-constant steps, multi-exit loops, and non-simplify-form failures.
