# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/Utils/MemRefUtils.h

## Purpose
Declares MemRef utility functions shared by transformations, analyses, and lowering support. The utilities focus on contiguity, linearized memory metadata, alias/view traversal, source-index reconstruction, and dead allocation cleanup.

## Important APIs/data structures
Key types are `MemrefValue`, `LinearizedDivKind`, and `LinearizedMemRefInfo`. Important functions include `isStaticShapeAndContiguousRowMajor`, overloads of `getLinearizedMemRefOffsetAndSize`, `eraseDeadAllocAndStores`, `computeSuffixProductIRBlock`, `skipFullyAliasingOperations`, `skipViewLikeOps`, and source-index resolvers for `expand_shape`, `collapse_shape`, and rank-reducing `subview`.

## Control flow
Most functions build or analyze IR from caller-provided builders, locations, values, and memref metadata. Alias-skipping routines walk defining operation chains; index resolvers append computed indices into caller-owned vectors.

## Dependencies
Includes `mlir/Dialect/MemRef/IR/MemRef.h` and uses MemRef operation classes, builders, locations, `OpFoldResult`, `PatternRewriter`, and typed values.

## Integration points
Used by MemRef transformations such as alias folding, flattening, integer emulation, dead store elimination, and view simplification. It provides the calculations that keep transformed access indices consistent with source views.

## Risks
Linearization is sensitive to bitwidth scaling, floor/ceil rounding, offsets, strides, and intra-data offsets. Source-index reconstruction must respect inbounds assumptions and dynamic dimensions. Alias skipping must distinguish full aliases from view-changing operations.

## Test/build signals
Unit or pattern tests should cover static and dynamic shapes, row-major contiguity, rank-reducing subviews, expand/collapse shape source indices, and narrow-type linearization with both floor and ceil size division.
