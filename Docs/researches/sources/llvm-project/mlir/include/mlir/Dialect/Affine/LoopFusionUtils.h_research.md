# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/LoopFusionUtils.h

## Purpose
Declares utility APIs for affine loop fusion feasibility, execution, strategy selection, statistics, compute-cost estimation, and producer-consumer memref discovery.

## Important APIs/data structures
`FusionResult` enumerates success and failure reasons. `FusionStrategy` distinguishes generic, producer-consumer, and sibling fusion, optionally carrying a sibling memref. `LoopNestStats` stores child-loop, op-count, and trip-count maps.

## Control flow
Fusion callers compute a source slice, call `canFuseLoops`, then call `fuseLoops` if feasible. Profitability helpers gather loop stats and compute costs; memref gathering identifies producer-consumer dependencies.

## Dependencies
Uses MLIR `Value`, `Operation`, `AffineForOp`, `ComputationSliceState`, and LLVM dense/small containers.

## Integration points
Backs the Affine loop fusion pass and tests for producer-consumer and sibling fusion strategies.

## Risks
`canFuseLoops` is documented as not feature complete and intended for testing in generic mode. Strategy-specific assumptions are tied to the Affine loop fusion pass and currently focus on single-memref relationships.

## Test/build signals
Tests should cover all `FusionResult` failures, sibling memref strategy construction, cost computation with constant and non-constant trip counts, and actual fusion preserving dependence order.
