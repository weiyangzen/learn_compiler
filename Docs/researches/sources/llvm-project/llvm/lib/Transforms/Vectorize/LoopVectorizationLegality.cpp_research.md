# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp

Source group: `group-006698-f7cd1c88228d`
Grouped report: `Docs/researches/groups/group-006698-f7cd1c88228d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp`
Purpose: central legality analysis for loop vectorization. It classifies inductions/reductions/recurrences, validates CFG shape, checks memory safety/dependences, handles if-conversion requirements, and decides whether special cases such as outer-loop vectorization, histograms, or early-exit loops are legal.

Important symbols/configuration:
- CLI knobs: `EnableIfConversion`, `AllowStridedPointerIVs`, `HintsAllowReordering`, `VectorizeSCEVCheckThreshold`, `PragmaVectorizeSCEVCheckThreshold`, `ForceScalableVectorization`, `EnableHistogramVectorization`.
- `LoopVectorizeHints` parses loop metadata, applies command-line overrides, and reports disablement through ORE.
- `canVectorize()` is the top-level gate sequence: CFG, if-conversion, instruction legality, countability/early-exit handling, memory legality, SCEV runtime-check complexity.
- `canVectorizeInstr` is the main per-instruction classifier for PHIs, reductions, inductions, calls/intrinsics, types, nontemporal ops, and outside-loop users.
- `canVectorizeMemory` delegates to `LoopAccessInfo` and adds special handling for invariant-address stores and indirect-unsafe histogram patterns.
- `isVectorizableEarlyExitLoop` and `canUncountableExitConditionLoadBeMoved` are the notable new legality paths for uncountable early exits.

Dependencies:
- Core analyses: `LoopInfo`, `DominatorTree`, `PredicatedScalarEvolution`, `LoopAccessInfo`, `AliasAnalysis`, `TargetLibraryInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`.
- Pattern matching via `PatternMatch`, recurrence/induction logic via `RecurrenceDescriptor` and `InductionDescriptor`.
- Uses TLI/VFDatabase to reason about vector library calls or scalarization fallbacks.

Integration role:
- Sits in front of the planner/cost model and establishes the legal search space the planner may consider.
- Exposes discovered structure to later stages: primary/widest inductions, reductions, fixed-order recurrences, masked ops, histogram matches, early-exit traits, runtime predicates.
- Also feeds user-facing diagnostics through `reportVectorizationFailure` and hint-specific remarks.

Risks:
- This file mixes pure legality with profitability-like hard thresholds (`VectorizeSCEVCheckThreshold`), which can hide feasible transformations behind compile-time heuristics.
- Many paths are conservative and shape-sensitive: outer loops require uniform nests; non-header PHIs are treated specially; predication support depends on exact instruction side-effect properties.
- Early-exit support is narrow and easy to break: no reductions/recurrences, strict latch/countability requirements, restricted load-movement conditions, read-write early exits still rejected later.
- Runtime-check predicates are crucial; outside-loop uses are only tolerated when PSE predicates are always true.

Study notes:
- `LoopVectorizeHints` is worth studying separately; it is the policy bridge between metadata, command-line flags, and legality.
- The legality object is not just “yes/no”; it accumulates structural facts later consumed by planning and cost modeling.
- The histogram path is a good example of legality recognizing a high-level idiom inside otherwise unsafe indirect memory dependences.
