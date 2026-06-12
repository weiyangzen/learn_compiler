# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Utils/ViewLikeInterfaceUtils.cpp

## Purpose

This file implements Affine dialect helpers for composing view-like offset, size, stride, and index metadata. It supports transformations that fold a producer view and a consumer view into one equivalent view, or that resolve indices and sizes through rank-reduced views. The utilities are small but central to canonicalizing operations that implement `OffsetSizeAndStrideOpInterface`.

## Important APIs/data structures

The exported APIs are `mergeOffsetsSizesAndStrides`, with both raw `OpFoldResult` arrays and `OffsetSizeAndStrideOpInterface` overloads; `resolveIndicesIntoOpWithOffsetsAndStrides`; and `resolveSizesIntoOpWithSizes`.

The functions use `OpBuilder`, `RewriterBase`, `Location`, `OpFoldResult`, `SmallVector`, `llvm::SmallBitVector`, and `OffsetSizeAndStrideOpInterface`. They rely on `bindSymbols`, `AffineExpr`, `AffineMap`, `makeComposedFoldedAffineApply`, and `getValueOrCreateConstantIndexOp` to produce folded affine expressions whenever possible instead of eagerly emitting arithmetic for static values.

## Control Flow

`mergeOffsetsSizesAndStrides` first sizes the combined output vectors to the producer rank. It then walks producer dimensions in order while tracking a separate consumer dimension index. For producer dimensions listed in `droppedProducerDims`, it copies producer offset, size, and stride unchanged. For retained dimensions, it computes the composed offset as `producer_offset + consumer_offset * producer_stride`, sets the size from the consumer size, and computes the composed stride as `consumer_stride * producer_stride`. The interface overload simply collects mixed offsets, sizes, and strides from producer and consumer ops, then delegates to the raw-array overload.

`resolveIndicesIntoOpWithOffsetsAndStrides` reconstructs source-rank indices from consumer indices by inserting zero indices for rank-reduced dimensions. It then computes each resolved index as `offset + index * stride` with a folded affine apply and converts the resulting `OpFoldResult` to an index-typed SSA value.

`resolveSizesIntoOpWithSizes` mirrors rank-reduced shape reconstruction. It walks source dimensions, preserving source sizes for reduced dimensions and otherwise consuming destination sizes in order.

## Dependencies

This file depends on the Affine view-like utility header, Affine IR operations, Arith utility helpers for materializing constants from `OpFoldResult`, and MLIR pattern matching/rewriter support. It uses no project-wide state and has no pass registration logic.

## Integration Points

The utilities integrate with view-like operations that expose mixed offsets, sizes, and strides through `OffsetSizeAndStrideOpInterface`. They are likely used by canonicalization or folding patterns for subview/extract_slice-style producer-consumer chains and by transformations resolving rank-reduced indexing back to source-rank indexing. Because they use affine folded apply helpers, their output composes cleanly with other affine simplification and canonicalization passes.

## Risks

The functions assume vector sizes and bitvectors match producer and consumer ranks; mismatches can manifest as out-of-range indexing or incorrect composition. `resolveIndicesIntoOpWithOffsetsAndStrides` clears after resizing `resolvedIndices`, so callers should treat the output as overwritten rather than preserving existing contents. Rank-reduced dimensions are resolved with zero indices, which is correct for dropped dimensions in the expected view semantics but would be wrong for non-unit or non-zero dropped positions if a caller supplied an incompatible bitvector. The affine folding path may emit `affine.apply` operations when expressions are not statically foldable, so insertion point and location must be appropriate.

## Test/build signals

Build coverage comes from compiling the Affine utility library. Good tests should cover producer-consumer offset/stride composition, dropped producer dimensions, all-static and mixed dynamic/static operands, rank-reduced index resolution, and size reconstruction. Negative or edge tests should cover empty ranks, multiple dropped dimensions, and cases where affine folding emits operations rather than attributes.
