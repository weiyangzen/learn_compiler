# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/IndexingUtils.h

## Purpose
`IndexingUtils.h` declares shared MLIR helpers for shape/index arithmetic, affine index linearization, permutation handling, and static tile-offset iteration. It is a cross-dialect utility header used by vectorization, slicing, tiling, and layout-sensitive rewrite code that needs consistent treatment of row-major strides, multi-dimensional offsets, and shape ratios.

## Important APIs/Data Structures
The static integer helpers include `computeSuffixProduct`, `computeStrides`, `computeElementwiseMul`, `computeSum`, `computeProduct`, `computeMaxLinearIndex`, `linearize`, `delinearize`, and `computeShapeRatio`. Parallel overloads operate on `AffineExpr`, including `linearize` and `delinearize` variants that combine affine expressions with static integer bases.

Permutation utilities include templated `applyPermutation`, `applyPermutationToVector`, `invertPermutationVector`, `isIdentityPermutation`, `isPermutationVector`, `computePermutationVector`, and `dropDims`. `getI64SubArray` extracts integer slices from `ArrayAttr`.

`computeLinearIndex` returns an `AffineExpr` plus `OpFoldResult` values suitable for composed affine application. `detail::TileOffsetRangeImpl`, `detail::TileOffsetRangeIterator`, and `StaticTileOffsetRange` provide a range-style iterator over tile offsets for decomposing larger shapes into tiled subshapes.

## Control Flow
Most APIs are pure computations: callers provide sizes, offsets, strides, permutations, or affine expressions, and receive computed vectors or expressions. The range iterator stores precomputed tile parameters and advances a linear index; dereferencing delegates to `getTileOffsets`, which dispatches to static or affine offset calculation based on the element type.

## Dependencies
The header depends on MLIR builders and support types (`mlir/IR/Builders.h`, `mlir/Support/LLVM.h`) plus LLVM containers and iterator support. It forward-declares `ArrayAttr` and relies on MLIR core types such as `AffineExpr`, `MLIRContext`, `OpFoldResult`, and `Value` being available through included builder/support headers.

## Integration Points
These helpers feed vector unrolling, transfer lowering, reshape/slice logic, and affine index construction. `StaticTileOffsetRange` is explicitly documented as useful for vector unrolling transformations, while permutation helpers are broadly reusable by transpose, transfer-map, and structured-op transformations.

## Risks
Several functions assert non-negative sizes or bounds-correct permutations; misuse can become debug-build assertions or invalid affine expressions. The affine-expression APIs rely on callers to avoid illegal operations such as multiplying two affine dimension expressions. `StaticTileOffsetRange` assumes `shape.size() >= tileShape.size()` and valid loop-order permutations.

## Test/Build Signals
This header is consumed by C++ implementation files and has no direct CMake target of its own. Build coverage comes from downstream MLIR dialect libraries that include it. Behavioral tests are expected through vector unrolling, affine indexing, reshape, and transfer-lowering tests that exercise generated offsets and permutations.
