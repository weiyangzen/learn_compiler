# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Analysis/AffineAnalysis.cpp

## Purpose
Implements affine analysis routines for loop parallelism, reduction recognition, affine apply reachability, index-set construction, memref access relations, and dependence analysis.

## Important APIs/data structures
Public APIs include `getSupportedReductions`, `isLoopParallel`, `isLoopMemoryParallel`, `getReachableAffineApplyOps`, `getIndexSet`, `MemRefAccess::getAccessRelation`, `MemRefAccess::getAccessMap`, `checkMemrefAccessDependence`, and `getDependenceComponents`. Key data structures are `LoopReduction`, `MemRefAccess`, `FlatAffineValueConstraints`, `IntegerRelation`, `IntegerPolyhedron`, and `DependenceComponent`.

## Control Flow
Loop-parallel checks first handle loop-carried reductions, then walk memory operations and side effects. Dependence analysis builds source and destination access relations, composes source with inverse destination to find same-memory accesses, adds ordering constraints for the requested loop depth, checks emptiness, and optionally computes direction/distance bounds. Index-set construction gathers enclosing affine ops and adds loop, parallel, and if domains.

## Dependencies
Depends on Presburger relations, slice analysis, affine loop utilities, affine ops/value maps, side-effect interfaces, view-like interfaces, LLVM type switching, and debug streams.

## Integration Points
Feeds affine loop transformations, parallelization checks, dependence queries, and transformation legality decisions elsewhere in the affine dialect. It consumes `FlatAffineValueConstraints` functionality implemented in `AffineStructures.cpp`.

## Risks
Unsupported affine expressions such as some mod/floordiv/ceildiv forms can yield failure. Side-effect detection is conservative. Dependence results depend on correct affine scope, dominance ordering, symbol alignment, and loop-depth assumptions. Floating-point reductions are treated as commutative by design.

## Test/build signals
Tests should cover reduction detection, parallel loop classification, local allocation filtering, dependence/no-dependence/failure outcomes, direction vector bounds, different loop depths, nested affine scopes, and composed affine.apply indices.
