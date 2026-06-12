# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Utils/Utils.cpp

## Purpose
This file implements shared Linalg dialect utilities for elementwise recognition, convolution/pooling matching, packing permutation metadata, loop nest generation, tiling slice construction, index offsetting, and tensor slice reinsertion. It is a support layer used by Linalg transformations that need to reason about indexing maps, iterator kinds, DPS operands, and shaped operand slices.

## Important APIs/data structures
Key public utilities include `RegionMatcher::matchAsScalarBinaryOp`, `getPackInverseDestPerm`, `getUnPackInverseSrcPerm`, `allIndexingsAreProjectedPermutation`, `hasOnlyScalarElementwiseOp`, `isElementwise`, `isParallelIterator`, `isReductionIterator`, `matchConvolutionOpOfType<>` specializations, `makeComposedPadHighOp`, `makeMemRefCopyOp`, `GenerateLoopNest<...>::doit`, `updateBoundsForCyclicDistribution`, `makeTiledShape`, `computeSliceParameters`, `computeTileOffsets`, `computeTileSizes`, `getTensorOutputTypes`, `insertSlicesBack`, `computeAllSliceParameters`, `makeTiledShapes`, `offsetIndices`, and `getReassociationMapForFoldingUnitDims`.

The main local helper structures are `TileCheck`, which walks affine expressions to detect dimensions affected by non-zero tile sizes, and `ConvMatcherBuilder`, which chains stride/dilation extraction, indexing-map matching, and body-pattern matching for many convolution and pooling layouts. `SliceParameters` carries offsets, sizes, and strides for `memref.subview` or `tensor.extract_slice` creation.

## Control Flow
Elementwise checks first validate loop iterator kinds and indexing maps, then inspect the scalar region body for allowed operations and result types. Convolution and pooling matching first handles named op fast paths by reading attributes, then falls back to interface-based generic matching: extract stride/dilation from affine add expressions, compare inferred indexing maps to expected layouts, and verify the `linalg.yield` body shape.

Loop generation has specializations for `scf.for`, `affine.for`, and `scf.parallel`. The `scf.parallel` specialization computes ranges, applies distribution-aware bound updates, and recurses through `generateParallelLoopNest` to group consecutive parallel iterators while preserving sequential loops. Tiling flows through `computeTileOffsets`, `computeTileSizes`, `computeSliceParameters`, and finally materializes either `memref.subview` or `tensor.extract_slice`.

## Dependencies
The file depends on MLIR affine, arith, func, linalg, memref, scf, tensor, and dialect utility headers, plus affine analysis/loop utilities and LLVM ADT helpers. It relies on generated/declared Linalg op classes and interfaces from `mlir/Dialect/Linalg/IR/Linalg.h`.

## Integration Points
These utilities are consumed by Linalg tiling, distribution, padding, bufferization-adjacent, convolution lowering, and named-op recognition passes. The convolution matchers bridge generic `linalg.generic` forms back to known named convolution/pooling semantics. The loop nest generator is an integration point between Linalg lowering and SCF/Affine loop dialects.

## Risks
Affine-pattern matching is strict: small changes in operand order, casts, indexing-map layout, or body shape can stop recognition. Tiling logic must carefully avoid out-of-bounds slices, especially for partial tiles, strided convolution windows, dynamic shapes, and rank-reducing slices. Distribution code assumes `procInfo` aligns with loop ranges and may assert on malformed callers. Several helper paths rely on asserts for invariants, so release builds may have less defensive behavior.

## Test/build signals
Build coverage comes through the Linalg utility library that compiles this translation unit with Affine/SCF/Tensor/MemRef dependencies. Useful behavioral tests are MLIR pass tests that exercise named and generic convolution matching, tiled Linalg ops with dynamic and static shapes, distributed loop generation, extract/insert slice reinsertion, and folding of high padding reuse.
