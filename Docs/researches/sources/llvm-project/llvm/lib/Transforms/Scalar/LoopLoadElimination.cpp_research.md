# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp

Source group: `group-006678-8e268ceea547`
Grouped report: `Docs/researches/groups/group-006678-8e268ceea547_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp`
Purpose: implements the `loop-load-elim` scalar pass, replacing loop-carried loads with forwarded values from prior-iteration stores when LoopAccessAnalysis can prove a distance-1 dependence, optionally via loop versioning plus runtime memchecks.

Important symbols/configuration:
- `CheckPerElim` and `LoadElimSCEVCheckThreshold` cap runtime alias checks and PSE predicate complexity.
- `StoreToLoadForwardingCandidate` models a `(StoreInst, LoadInst)` pair and validates “distance of one” with `PredicatedScalarEvolution`, `getPtrStride`, and `SCEVAddRecExpr`.
- `LoadEliminationForLoop::processLoop()` is the main pipeline: discover dependences, reject ambiguous/multi-store cases, collect memchecks, version loop if needed, then rewrite loads into a preheader load + loop-header `phi`.
- `NumLoopLoadEliminted` tracks successful eliminations.

Dependencies:
- Heavy use of `LoopAccessInfo` / `MemoryDepChecker` / runtime pointer checking from LAA.
- Requires `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `PredicatedScalarEvolution`, `BlockFrequencyInfo`, `ProfileSummaryInfo`, `LoopVersioning`, and `SCEVExpander`.
- Uses `simplifyLoop` up front to canonicalize loops before analysis.

Integration role:
- Runs as a function pass over innermost rotated loops with exiting blocks.
- Preserves only dominator tree and loop analysis on change; clears cached `LoopAccessInfoManager` state after mutation.
- Fits after loop canonicalization and relies on SCEV/LAA precision to expose redundant backedge loads.

Risks:
- Deliberately limited to unit strides (`abs(stride) == 1`), unconditional header loads, single-source forwarding, and loops in simplify form.
- Versioning is refused for convergent ops and size-optimized code.
- Candidate pointers may cease to be `SCEVAddRecExpr` after versioning and must be revalidated.
- The preheader “initial load” changes execution placement, so conditional loads are excluded to avoid making memory accesses unconditional.

Study notes:
- The transform pattern is: preheader initial load, loop-header `phi`, replace uses of the original loop load, then original load becomes dead.
- `removeDependencesFromMultipleStores()` is an important conservatism point: same-block later store wins only in the trivial, ordered case.
- Runtime alias checks are targeted only at stores on the forwarding path versus candidate load pointers, not all loop accesses.
