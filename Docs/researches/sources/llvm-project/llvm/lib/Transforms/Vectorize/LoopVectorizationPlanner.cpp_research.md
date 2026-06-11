# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.cpp

Source group: `group-006698-f7cd1c88228d`
Grouped report: `Docs/researches/groups/group-006698-f7cd1c88228d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.cpp`
Purpose: implements vectorization-factor selection logic that is independent of detailed per-plan cost modeling, plus planner-side profitability comparison utilities. It translates legality and target properties into feasible fixed/scalable VF ranges and outer-loop VF choices.

Important symbols/configuration:
- CLI knobs: `MaximizeBandwidth`, `UseWiderVFIfCallVariantsPresent`, `ConsiderRegPressure`, `ForceTargetSupportsScalableVectors`, `PreferInLoopReductions`, `ForceTargetSupportsMaskedMemoryOps`, `ForceTargetSupportsGatherScatterOps`.
- `VFSelectionContext` is the main state holder for target/legality-driven VF selection.
- `computeFeasibleMaxVF` computes max safe fixed/scalable VFs from dependence limits, target register width, user hints, trip count, masking/epilogue constraints.
- `isScalableVectorizationAllowed` and `getMaxLegalScalableVF` centralize scalable-vector gating.
- `collectElementTypesForWidening`, `getSmallestAndWidestTypes`, `collectInLoopReductions`, `computeMinimalBitwidths` prepare inputs for later costing/planning.
- `LoopVectorizationPlanner::isMoreProfitable` compares candidate VFs using per-lane cost, estimated vscale, code-size mode, and small-trip-count tail behavior.
- `computeVPlanOuterloopVF` picks an outer-loop VF directly from target register width or the user VF.

Dependencies:
- Tight coupling to `LoopVectorizationLegality`, `TargetTransformInfo`, `PredicatedScalarEvolution`, `OptimizationRemarkEmitter`, and reduction descriptors.
- Uses TTI register-width hooks, `vscale_range` attributes, and legality’s safe-width/dependence information.
- Planner-side comparisons assume later VPlan cost results and scalar fallback costs are available.

Integration role:
- Bridges legality and detailed VPlan costing: determines which VFs are worth building/costing at all.
- Encodes target policy decisions such as bandwidth maximization, masked/gather/scatter legality, scalable enablement, and register-pressure screening.
- Supplies outer-loop vectorization with a simpler VF derivation path than inner-loop candidate enumeration.

Risks:
- Several decisions are heuristic and target-policy-heavy; small changes in TTI hooks or flags can materially alter search space.
- Scalable VF handling relies on conservative global checks against a maximal scalable VF; unsupported one-off operations can disable all scalable candidates.
- Trip-count clamping and scalar-epilogue adjustments are subtle; wrong assumptions can create dead vector loops or distort profitability.
- The profitability comparison uses estimated `vscale` and simplified total-cost formulas, so results depend on tuning assumptions rather than exact runtime behavior.

Study notes:
- This file is mainly “candidate space construction”, not actual VPlan building.
- Follow `computeFeasibleMaxVF` first; it is the best summary of how legality, target width, and user hints interact.
- The distinction between fixed/scalable VF pairs is central to newer LLVM vectorizer behavior.
