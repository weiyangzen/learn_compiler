# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Analysis/AffineAnalysis.h

## Purpose
Declares core Affine dialect analysis APIs for reductions, loop parallelism, reachable affine applications, index sets, memref access relations, and dependence checking.

## Important APIs/data structures
`LoopReduction` describes a reduction kind, iteration-argument position, and reduced value. `MemRefAccess` wraps affine load/store access state and can build access relations/value maps. `DependenceComponent` stores per-loop dependence distance/direction intervals. `DependenceResult` classifies dependence, no-dependence, or unsupported failure.

## Control flow
Clients form `MemRefAccess` objects, derive access relations, and call `checkMemrefAccessDependence`. Loop-level callers use `isLoopParallel`, `isLoopMemoryParallel`, and `getDependenceComponents` to aggregate those checks.

## Dependencies
Depends on Presburger integer relations, Arith atomic RMW kinds, MLIR `Value`, and Affine analysis/value-map forward declarations.

## Integration points
Feeds affine parallelization, loop fusion, tiling legality, scalar replacement, and other transformation utilities that require dependence or reduction information.

## Risks
Many APIs return failure for unsupported cases such as unhandled index sets or relation construction. Alias analysis is explicitly not covered by `MemRefAccess` equality, so callers must handle memref aliasing separately.

## Test/build signals
Dependence tests should cover read/write combinations, `allowRAR`, loop-depth-sensitive components, reductions accepted by `isLoopParallel`, and unsupported affine cases that must fail conservatively.
