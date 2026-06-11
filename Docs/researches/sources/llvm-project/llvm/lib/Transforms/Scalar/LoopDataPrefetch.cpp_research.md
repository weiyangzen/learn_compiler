# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopDataPrefetch.cpp

Source group: `group-006676-66a478ce4095`
Grouped report: `Docs/researches/groups/group-006676-66a478ce4095_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopDataPrefetch.cpp`
- Purpose: function pass that inserts `llvm.prefetch` intrinsics for strided memory accesses in innermost loops.
- Important symbols/configuration:
  - CLI knobs: `loop-prefetch-writes`, `prefetch-distance`, `min-prefetch-stride`, `max-prefetch-iters-ahead`.
  - `LoopDataPrefetch` class owns analysis pointers and policy helpers (`getPrefetchDistance`, `getMinPrefetchStride`, `doPrefetchWrites`), deferring defaults to `TargetTransformInfo` unless flags override.
  - `Prefetch` struct groups nearby accesses by SCEV address recurrence and tracks a single insertion point / write-vs-read mode.
  - `run()`: skips entirely unless target supplies nonzero prefetch distance and cache line size; walks loops depth-first.
  - `runOnLoop()`: innermost-only scan; rejects loops already containing prefetch intrinsics, computes loop size and iterations-ahead, groups strided accesses, filters by stride, expands future address with `SCEVExpander`, inserts `Intrinsic::prefetch`.
- Dependencies:
  - `ScalarEvolution` for identifying address `SCEVAddRecExpr` and advancing by `ItersAhead * step`.
  - `CodeMetrics` and `AssumptionCache` for loop size / ephemeral values.
  - `TargetTransformInfo` drives all target-specific profitability and capability decisions.
  - `OptimizationRemarkEmitter` reports inserted prefetches.
  - Both legacy and new PM entrypoints are present.
- Integration role: target-aware late scalar optimization that can improve memory latency hiding without changing loop structure.
- Risks/limitations:
  - Innermost loops only.
  - Requires strided SCEV-recognizable addresses; invariant or non-AddRec pointers are ignored.
  - Duplicate suppression is cache-line based and only when pointer differences fold to constants.
  - Existing prefetch in loop disables the pass entirely.
  - `std::abs(ConstStride->getAPInt().getSExtValue())` narrows to host integer width; large APInt strides depend on representability.
- Study notes:
  - The core heuristic is `ItersAhead = PrefetchDistance / LoopSize`, capped by target max and trip count.
  - `Prefetch::addInstruction` is important: one prefetch may cover multiple nearby accesses and moves insertion to nearest common dominator.
  - Write-prefetching is opt-in via target or flag.
