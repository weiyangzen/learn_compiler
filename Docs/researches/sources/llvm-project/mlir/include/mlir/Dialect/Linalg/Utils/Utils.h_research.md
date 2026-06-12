# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Utils/Utils.h

## Purpose
This header declares utility routines used by Linalg transformations and lowering code. It centralizes classification helpers, tiling slice construction, fusion helpers, loop distribution support, convolution matching, and generic region/loop utilities that are shared by the transform APIs.

## Important APIs/data structures
Key APIs include `allIndexingsAreProjectedPermutation`, `hasOnlyScalarElementwiseOp`, `isElementwise`, iterator classifiers, `makeComposedPadHighOp`, `makeMemRefCopyOp`, and `getReassociationMapForFoldingUnitDims`. Tiling helpers include `computeTileOffsets`, `computeTileSizes`, `getTensorOutputTypes`, `insertSlicesBack`, `computeSliceParameters`, `computeAllSliceParameters`, `makeTiledShape`, `makeTiledShapes`, and `offsetIndices`. Data structures include `DilationsAndStrides`, `SliceParameters`, `FusionInfo`, `ProcInfo`, `LinalgLoopDistributionOptions`, `RegionMatcher`, and templated `GenerateLoopNest`.

## Control flow
Most utilities are called from transformations after an operation has been selected and basic preconditions are known. Tiling flows compute offsets and sizes, derive slice parameters, materialize tiled shapes, clone or fuse producers, and then insert results back into larger tensors. Distribution flows query processor information through callbacks and adjust loop bounds through `updateBoundsForCyclicDistribution`.

## Dependencies
The header depends on Linalg ops, packing metadata, affine expressions/maps, tensor extract slices, SCF loop ranges, memref/tensor values, iterator type utilities, and MLIR pattern/building infrastructure. It forward-declares several classes and relies on definitions from the Linalg dialect and common MLIR IR support.

## Integration points
The utilities are integration glue between Linalg IR and transform implementation files. Fusion helpers integrate tiled tensor consumers with Linalg producers. Distribution options connect generated loops to processor IDs and processor counts. `RegionMatcher` supports recognizers for specialized rewrites, and `GenerateLoopNest` is a shared loop emission primitive.

## Risks
Several helpers assume projected permutation indexing, matching ranks, or consistent non-zero tile conventions. Misaligned `ivs`, tile sizes, bounds, or affine maps can create malformed slices. Distribution callbacks must return processor information matching the parallel loop ranges. Convolution matching infers strides and dilations from indexing maps, so unsupported map forms can prevent recognition.

## Test/build signals
Useful tests should exercise tiling slice construction for static and dynamic shapes, no-tiling zero tile sizes, tensor and memref insertion paths, producer fusion after tiling, cyclic distribution variants, convolution matcher defaults, and region matching. Build signals are C++ compile coverage from Linalg transform implementation files.
