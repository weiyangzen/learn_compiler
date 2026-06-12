# Research: sources/llvm-project/polly/lib/Analysis/PruneUnprofitable.cpp

## Purpose

`PruneUnprofitable.cpp` implements a pass helper that invalidates SCoPs considered not profitable enough to optimize. It keeps Polly from spending later optimization effort on regions that are unlikely to produce meaningful improvements, unless unprofitable processing is explicitly enabled.

## Important APIs/Data Structures

- `runPruneUnprofitable(Scop &S)`: the public entry point implemented in this file.
- `updateStatistics(Scop &S, bool Pruned)`: local helper for LLVM statistics.
- LLVM `STATISTIC` counters:
  - `ScopsProcessed`
  - `ScopsPruned`
  - `ScopsSurvived`
  - `NumPrunedLoops`
  - `NumPrunedBoxedLoops`
  - `NumPrunedAffineLoops`
  - `NumLoopsInScop`
  - `NumBoxedLoops`
  - `NumAffineLoops`
- `Scop::ScopStatistics`: supplies affine and boxed loop counts.
- `S.isProfitable(true)`: profitability query.
- `S.invalidate(PROFITABLE, DebugLoc())`: marks the SCoP invalid for profitability.

## Control Flow

`runPruneUnprofitable` first checks `PollyProcessUnprofitable`. If that option is active, it emits a debug note and returns without pruning. Otherwise, it increments the processed counter and asks the SCoP whether it is profitable with scalar accesses treated as unprofitable.

If the SCoP is not profitable, the function emits a debug message, invalidates the SCoP with assumption kind `PROFITABLE`, and records pruned-loop statistics. If it is profitable, it records surviving-loop statistics. The function returns `false` in both cases.

## Dependencies

The file includes Polly prune, SCoP detection, and SCoP info headers, plus LLVM statistics, debug locations, debug support, and raw streams. It uses `POLLY_DEBUG` with local `DEBUG_TYPE` set to `polly-prune-unprofitable`.

## Integration Points

The pass operates after SCoP construction because it asks `Scop` for profitability and statistics. Invalidating with `PROFITABLE` integrates with Polly's assumption/invalidation model so later phases can skip the SCoP.

## Risks

- The behavior is gated by `PollyProcessUnprofitable`; when that is active, no statistics for processed/pruned/survived SCoPs are updated after the early return.
- The profitability call passes `true`, so scalar accesses are considered unprofitable in this pruning decision.
- The function always returns `false`; callers must rely on the SCoP invalidation state rather than the return value to observe pruning.

## Test/Build Signals

The file declares LLVM `STATISTIC` counters, making `-stats` output a direct observable signal. Debug builds can emit `polly-prune-unprofitable` messages through `POLLY_DEBUG`. The pass uses `DebugLoc()` without a concrete source location when invalidating for profitability.
