# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp`
- Purpose: outer-loop unroll-and-jam driver. It decides whether a 2-level loop nest should be unrolled on the outer loop and jammed into the inner loop, delegating the structural rewrite to `UnrollAndJamLoop()` in utils.
- Important symbols/config: metadata keys `llvm.loop.unroll_and_jam.*` control followup loop IDs and pragmas. Hidden CLI knobs include `allow-unroll-and-jam`, `unroll-and-jam-count`, `unroll-and-jam-threshold`, and `pragma-unroll-and-jam-threshold`.
- Decision logic: `computeUnrollAndJamCount()` starts from general unroll heuristics via shared `computeUnrollCount()` from `LoopUnrollPass.cpp`, then adjusts for inner-loop size, remainder legality, explicit pragma/requested counts, and extra profitability checks such as requiring a single-block inner loop and at least one outer-loop-invariant load in the inner loop.
- Key dependencies: `TargetTransformInfo::UnrollingPreferences` and `PeelingPreferences`, `ScalarEvolution` for trip count/multiple, `DependenceInfo` and `isSafeToUnrollAndJam()` for legality, `CodeMetrics` via `UnrollCostEstimator`, `OptimizationRemarkEmitter`, and loop metadata helpers like `makeFollowupLoopID()`.
- Integration role: supports loop-nest PM via `LoopUnrollAndJamPass::run(LoopNest&, ...)`; iterates loops in reverse-nest worklist order and marks deleted loops through `LPMUpdater`. Preserves `LoopNestAnalysis` only if no loop was removed.
- Risks: heuristics are intentionally conservative and can reject profitable cases; code comments note shared count computation is polluted by regular unroll options; profitability relies on a simple invariant-load signal, not full performance modeling.
