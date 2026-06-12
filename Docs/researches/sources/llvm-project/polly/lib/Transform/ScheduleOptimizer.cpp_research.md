# Research: sources/llvm-project/polly/lib/Transform/ScheduleOptimizer.cpp

## Purpose

`ScheduleOptimizer.cpp` is Polly's central ISL schedule optimization driver. It optionally applies user-directed transformations, computes a new schedule from dependence constraints using ISL's scheduler, and applies post-scheduling rewrites such as greedy fusion, matrix multiplication pattern optimization, tiling, register tiling, and prevectorization.

## Important APIs and Data Structures

- `polly::runIslScheduleOptimizer(Scop &S, TargetTransformInfo *TTI, DependenceAnalysis::Result &Deps)`: exported entry point.
- `runIslScheduleOptimizerImpl`: main implementation routine that owns the scheduling pipeline.
- `OptimizerAdditionalInfoTy`: carries `TargetTransformInfo`, `Dependences`, pattern/postopt/prevectorization flags, dependence invalidation state, and an ISL operation guard.
- `ScheduleTreeOptimizer`: local class providing `optimizeSchedule`, `optimizeScheduleNode`, `optimizeBand`, tiling, prevectorization, profitability checks, and full/partial tile isolation.
- `InsertSimdMarkers`: schedule-node rewriter that adds `SIMD` marks to innermost vector bands.

## Control Flow

The optimizer first skips empty SCoPs after marking them optimized. For nonempty SCoPs, it records statistics and starts from `Scop::getScheduleTree`. If pragma-based optimization is enabled, manual transformations are attempted first; if they change the schedule, heuristic rescheduling is skipped.

Without user transformations and when heuristics are allowed, the pass retrieves statement-level dependences, validates the dependence context, builds validity and proximity maps, optionally gists dependences by the SCoP domain, configures ISL scheduler options, and computes a schedule under `ScheduleComputeOut` quota protection.

After scheduling, optional greedy fusion rewrites the schedule with validity dependences. Then `ScheduleTreeOptimizer::optimizeSchedule` walks band nodes bottom-up. Pattern optimization calls the matrix-multiply optimizer first; otherwise tileable innermost permutable bands can receive first-level, second-level, and register tiling. If a vectorizer is selected, the optimizer strip-mines a coincident dimension, isolates full vector-width partial tiles, sinks the point loop inward, and marks innermost bands with `SIMD`.

Finally, the pass checks ISL quota and error state, rejects null schedules, applies a profitability check unless the schedule came from user transformations, installs the schedule with `S.setScheduleTree`, marks the SCoP optimized, and abandons dependence results if pattern rewrites changed accesses.

## Dependencies

This file depends on `DependenceInfo`, `ManualOptimizer`, `MatmulOptimizer`, `ScheduleTreeTransform`, `ScopInfo`, `CodeGeneration` vectorizer options, LLVM `TargetTransformInfo`, optimization remarks, statistics, and ISL scheduler options. It uses schedule-tree utilities such as `tileNode`, `applyRegisterTiling`, `getPartialTilePrefixes`, `getIsolateOptions`, `applyGreedyFusion`, and `hoistExtensionNodes`.

## Integration Points

The public function is called by Polly's optimizer pipeline. It is the main consumer of dependence analysis for rescheduling and the main producer of optimized schedule trees. It integrates with manual metadata-driven transforms before heuristic optimization, with `MatmulOptimizer.cpp` for pattern-specific rewriting, and with `ScheduleTreeTransform.cpp` for reusable tree surgery.

The `polly-print-opt-isl` option prints the calculated schedule, and `polly-optimized-scops` dumps the optimized SCoP. Statistics distinguish original, post-scheduler, and post-optimizer schedule tree shapes.

## Risks

The optimizer is sensitive to option combinations. Disabling rescheduling also disables postopts that rely on ISL's coincidence/permutability annotations. User transformations take precedence and bypass profitability checks. Dependence simplification can speed scheduling but may introduce conservative constraints that block some transformations.

ISL quota exhaustion, context mismatches, invalid dependence information, and scheduler errors all cause early returns. Pattern optimizations mutate access relations and add statements, so dependence invalidation through `DepsChanged` is essential. The profitability check only compares schedule maps and may miss profitable schedule-tree-only changes.

## Test and Build Signals

Tests should cover rescheduling, disabled heuristics metadata, manual transformation precedence, tiling option combinations, prevectorization with SIMD marks, greedy fusion, and matrix-multiply pattern optimization. `-polly-print-opt-isl` and LLVM `STATISTIC` counters are useful behavioral signals. Build coverage needs ISL scheduler options, LLVM pass/statistic support, and Polly schedule-tree transform headers.
