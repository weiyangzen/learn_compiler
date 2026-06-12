# Research: sources/llvm-project/mlir/include/mlir/Interfaces/InferStridedMetadataInterface.h

## Purpose
This header defines the C++ lattice carrier for strided metadata range inference and includes the generated operation interface declarations. It models ranges for offsets, sizes, and strides of shaped values.

## Important APIs/Data Structures
`StridedMetadataRange` stores optional offset ranges plus size and stride range vectors. It provides `getRanked`, `getMaxRanges`, `isUninitialized`, mutable/const accessors for offsets/sizes/strides, equality, printing, and `join`. `SetStridedMetadataRangeFn` is the callback used by interface implementations.

## Control Flow
Analyses pass operand strided metadata ranges to operations. Implementations infer result metadata and report it through callbacks. Joins merge two facts element-wise using `ConstantIntRanges::rangeUnion`, with uninitialized facts acting as identity.

## Dependencies
The header includes `mlir/Interfaces/InferIntRangeInterface.h`, relying on `ConstantIntRanges` and `GetIntRangeFn`. It also uses LLVM `zip_equal`, `map_to_vector`, MLIR `Value`, and function references.

## Integration Points
Shape, memref, tensor, and view-like analyses use this lattice to reason about static and dynamic strided metadata. It composes with integer range analysis through the `getIntRange` callback passed to the generated interface method.

## Risks
`join` uses `zip_equal`, so mismatched ranks assert rather than degrade gracefully. Offsets use optional storage to represent uninitialized metadata, while sizes and strides are plain vectors; implementations must preserve rank consistency. Overly broad max ranges can erase useful precision.

## Test/Build Signals
Tests should cover ranked creation, max-range construction, uninitialized joins, element-wise range union, rank mismatch safeguards, and printing. Interface tests should validate result metadata inference for view-like ops.
