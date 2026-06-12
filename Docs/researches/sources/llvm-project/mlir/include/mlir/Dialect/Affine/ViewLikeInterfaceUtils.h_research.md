# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/ViewLikeInterfaceUtils.h

## Purpose
Declares Affine utilities for composing offsets, sizes, strides, and indices through view-like operations.

## Important APIs/data structures
`mergeOffsetsSizesAndStrides` combines producer and consumer slice metadata. `resolveIndicesIntoOpWithOffsetsAndStrides` rewrites consumer indices through source offsets/strides and dropped dimensions. `resolveSizesIntoOpWithSizes` composes source and destination sizes with rank-reduction information.

## Control flow
Callers gather mixed static/dynamic offsets, sizes, strides, and rank-reduced dimensions, then receive combined `OpFoldResult` metadata or resolved `Value` indices for folded view operations.

## Dependencies
Includes static value utilities, op definitions, and `ViewLikeInterface`; uses `RewriterBase`, `OpBuilder`, and `SmallBitVector`.

## Integration points
Used by affine/memref alias folding and slice composition transforms, especially when folding subview-like producers into consumers.

## Risks
Rank-reduced dimension bitvectors must align with source rank. The header contains a stray non-ASCII character in a comment after an example memref type, which is harmless to compilation but notable in an otherwise ASCII-heavy codebase.

## Test/build signals
Tests should cover static/dynamic offset composition, dropped dimensions, consumer index resolution, and size resolution for rank-reduced source/destination combinations.
