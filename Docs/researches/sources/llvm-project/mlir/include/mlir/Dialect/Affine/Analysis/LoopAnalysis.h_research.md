# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Analysis/LoopAnalysis.h

## Purpose
Declares Affine loop analysis utilities for trip counts, invariant/contiguous memory access detection, vectorization structure, shifting legality, tiling legality, and cyclic dependence detection.

## Important APIs/data structures
Key APIs include `getTripCountMapAndOperands`, `getConstantTripCount`, `getLargestDivisorOfTripCount`, templated `isInvariantAccess` and `isContiguousAccess`, vectorizable body checks using `NestedPattern`, `isOpwiseShiftValid`, `isTilingValid`, and `hasCyclicDependence`.

## Control flow
Analyses inspect affine loop bounds, affine load/store indices, nested operation patterns, and dependence components. The functions are conservative when layout maps, conditionals, or unsupported affine forms appear.

## Dependencies
Uses affine maps/expressions, operation/value abstractions, optional values, and `NestedPattern` from the Affine analysis matcher.

## Integration points
Used by vectorization, tiling, loop skewing, unroll-jam, and legality checks before affine transformations.

## Risks
Template APIs depend on load/store operations exposing expected affine interfaces. Contiguity currently supports no layout map or identity layout only, so non-identity memrefs fail conservatively.

## Test/build signals
Tests should include constant and symbolic trip counts, non-trivial divisor inference, invariant and varying access patterns, non-identity memref layouts, vectorizable body matching, and negative-dependence tiling rejection.
