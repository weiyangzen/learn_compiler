# Research: sources/llvm-project/polly/include/polly/PruneUnprofitable.h

## Purpose

`PruneUnprofitable.h` declares a SCoP pass that removes or rejects SCoPs that are unlikely to benefit from Polly optimization.

## Important APIs and Data Structures

- `bool runPruneUnprofitable(Scop &S)` is the only exported API and returns whether the SCoP changed or was pruned.
- `Scop` is forward-declared.

## Control Flow

After SCoP construction and early simplification, the pass evaluates profitability criteria on the SCoP model. If the SCoP is too small, scalar-heavy, or otherwise not worth transforming, it prunes it from the optimization path.

## Dependencies

This header has no direct includes and depends only on the Polly `Scop` abstraction.

## Integration Points

`Pass/PhaseManager.h` has a `PruneUnprofitable` phase. It complements detection-time profitability checks in `ScopDetection.h` and SCoP-level profitability logic in `ScopInfo.h`.

## Risks

Overly aggressive pruning loses optimization opportunities; overly weak pruning wastes compile time and may generate slower code. The pass must avoid corrupting later phases if it marks or empties a SCoP.

## Test and Build Signals

Tests should include profitable and unprofitable SCoP examples and verify whether later optimization/codegen runs. Build signals are limited to signature mismatches with `Scop`.
