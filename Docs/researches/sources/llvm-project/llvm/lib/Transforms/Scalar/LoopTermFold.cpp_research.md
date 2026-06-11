# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopTermFold.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopTermFold.cpp`
- Purpose: late loop canonicalization pass that rewrites a loop latch exit test from one induction variable to another equivalent IV when the original IV is almost dead. The transform removes the last useful exit-condition use of one IV and can expose dead PHIs/increments.
- Important symbols: `canFoldTermCondOfLoop()` is the legality/profitability filter; it requires an innermost simplified loop, loop-invariant backedge count, latch `br` with single-use `icmp`, and a simple recurrence recognized by `matchSimpleRecurrence`. `RunTermFold()` performs the rewrite, expands the replacement terminal value with `SCEVExpander`, swaps latch successors if needed, and deletes dead PHIs.
- Key dependencies: heavy use of `ScalarEvolution`/`SCEVAddRecExpr` for recurrence reasoning and exit-iteration evaluation; `DominatorTree` plus `mustExecuteUBIfPoisonOnPathTo()` for poison safety; `TargetTransformInfo` for expansion-cost gating; optional `MemorySSAUpdater` for cleanup after dead-PHI deletion.
- Integration role: implemented for both legacy `LoopPass` and new PM `LoopTermFoldPass`; preserves most loop analyses when unchanged and explicitly preserves `MemorySSAAnalysis` when updated. Registered as `"loop-term-fold"`.
- Risks: only handles a narrow latch shape and only `icmp eq` replacement form; picks the last legal alternate IV rather than an optimal one; poison handling is subtle and may require dropping poison-generating flags on the chosen post-inc instruction; safe expansion and cost budget are central to avoiding compile-time/runtime regressions.
- Study notes: the profitability heuristic is minimal and mostly “do this only if the old IV becomes dead”; the pass is very SCEV-driven and assumes late-pipeline canonical loop structure.
