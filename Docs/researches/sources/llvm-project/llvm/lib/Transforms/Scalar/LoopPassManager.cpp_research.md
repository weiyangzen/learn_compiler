# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopPassManager.cpp

Source group: `group-006678-8e268ceea547`
Grouped report: `Docs/researches/groups/group-006678-8e268ceea547_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopPassManager.cpp`
Purpose: provides the loop pass manager implementation, including mixed scheduling of ordinary loop passes and loop-nest passes, plus the function-to-loop adaptor that canonicalizes functions and drives loop worklists.

Important symbols/configuration:
- Specialized `PassManager<Loop,...>::run()` dispatches to `runWithLoopNestPasses` or `runWithoutLoopNestPasses`.
- `runWithLoopNestPasses()` maintains a cached `LoopNest` object, rebuilds it when invalidated or when `LPMUpdater` reports structural change, and interleaves loop and loop-nest passes according to `IsLoopNestPass`.
- `FunctionToLoopPassAdaptor::run()` runs a small canonicalization FPM first, builds `LoopStandardAnalysisResults`, seeds the worklist, and iterates passes with `LPMUpdater`.
- `printPipeline()` methods serialize loop/loop-nest pass pipelines and adaptor syntax (`loop(...)` vs `loop-mssa(...)`).

Dependencies:
- Uses `LoopAnalysisManager`, `LoopAnalysisManagerFunctionProxy`, `PassInstrumentationAnalysis`, `MemorySSAAnalysis`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `TargetLibraryInfo`, and `TargetTransformInfo`.
- Relies on `LPMUpdater` to track deleted loops, sibling/child additions, and loop-nest invalidation.

Integration role:
- Core infrastructure for the new PM’s loop pipeline.
- Establishes contracts for loop passes: they may mutate the current loop, but invalidation is handled incrementally at loop granularity.
- Enforces optional MemorySSA discipline: if `UseMemorySSA` is enabled, any loop pass that fails to preserve it triggers `reportFatalUsageError`.

Risks:
- The comment in `PassManager<Loop,...>::run()` notes preserved-analysis handling is not fully correct for all parent/nested-loop invalidation cases.
- `LoopNest` validity currently piggybacks on `PreservedAnalyses` plus updater state; the file explicitly says this is an abuse and should move fully to `LPMUpdater`.
- In debug builds it assumes loops remain recursively in LCSSA form before each non-skipped pass.

Study notes:
- The adaptor uses postorder-like processing for ordinary loop mode and top-level-only processing for loop-nest mode.
- `Updater.setParentLoop(...)` after each pass is subtle but important: parent pointers can change during transforms, and stale values would break worklist mutation helpers.
