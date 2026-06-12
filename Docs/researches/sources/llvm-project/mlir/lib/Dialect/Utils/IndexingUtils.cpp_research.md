# Research: sources/llvm-project/mlir/lib/Dialect/Utils/IndexingUtils.cpp

## Purpose
Implements common index math utilities for static integers, affine expressions, permutation vectors, linear indexing, shape ratios, and tile offset ranges.

## Important APIs/data structures
Core helpers include `computeSuffixProduct`, `computeElementwiseMul`, `computeProduct`, `linearize`, `delinearize`, `computeShapeRatio`, `invertPermutationVector`, `isPermutationVector`, `computePermutationVector`, `dropDims`, `getI64SubArray`, `computeLinearIndex`, and `detail::TileOffsetRangeImpl`. Generic internal templates share algorithms between integer and affine expression variants.

## Control Flow
The file first defines generic suffix-product, elementwise multiplication, linearization, and delinearization templates. Static integer wrappers assert nonnegative or positive inputs as required. Affine wrappers construct constant expressions and use affine floor division. Permutation helpers validate or transform dimension order vectors. `computeLinearIndex` builds an affine expression over symbols and associated `OpFoldResult` values. `TileOffsetRangeImpl` pads tile shape, computes inverse loop order, derives slice strides, and maps linear tile indices to static or dynamic offsets.

## Dependencies
Depends on indexing and static value utility headers, affine expressions, builders, builtin attributes, MLIR context, and LLVM STL extras.

## Integration Points
Used by dialect transformations that need layout indexing, tiling, slicing, permutation normalization, or conversion between multidimensional and linear coordinates.

## Risks
Many functions rely on assertions for preconditions such as positive strides, valid permutations, and exact shape divisibility. Release builds may not guard invalid inputs. `computeShapeRatio` rejects non-integral ratios but assumes positive dimensions.

## Test/build signals
Tests should cover empty vectors, rank mismatches, permutation inversion, dimension dropping, affine and integer linearization, delinearization, tile offsets with loop order, and invalid non-divisible shape ratios. Build signal is `MLIRDialectUtils`.
