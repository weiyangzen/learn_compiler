# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/ExtractSliceFromReshapeUtils.cpp

## Purpose
This file implements helper logic for rewriting slices of reshape results into slices of reshape sources, especially for `tensor.extract_slice` over `tensor.collapse_shape`. It provides utilities that invert slice and collapse-shape indexing and a simplification path for collapses that can be represented by rank-reducing extraction.

## Important APIs/data structures
- `ExtractSliceFromCollapseHelper::create` builds a helper from a `tensor.collapse_shape` and either an `ExtractSliceOp` or explicit `Range` slice parameters.
- `ExtractSliceFromCollapseHelper::emitLoopNestBody` emits the body logic for tiled extraction and reinsertion.
- `simplifyCollapseShapeWithRankReducingExtractSlice` creates an extract slice before an optional reduced `tensor.collapse_shape`.
- `DimAndIndex` models a dimension number paired with an index value.
- `SliceFromCollapseHelper`, `ReassociationIndices`, `Range`, and `OpFoldResult` carry reshape and slice state.

## Control Flow
Creation first verifies that the extract slice uses the given collapse op as source, converts mixed offsets/sizes/strides into `Range` records, and rejects collapses that a rank-reducing slice simplification can already handle. It then reifies collapse result shape, computes linearized and sliced dimension bitvectors, records input/output shapes, and gathers tile sizes for dimensions that are both sliced and linearized. During loop body emission, tiled induction variables are mapped back through slice indexing and collapse indexing with affine linearize/delinearize operations, source slice parameters are computed, an `ExtractSliceOp` is emitted, and the result is collapsed back before returning insert parameters.

## Dependencies
The file uses Affine dialect operations, arithmetic utility helpers, Tensor IR, tensor transform utility headers, reshape utility helpers, and static value utilities. Its indexing logic depends on affine `AffineDelinearizeIndexOp`, composed affine apply builders, Tensor shape reification, and reshape reassociation metadata.

## Integration Points
The helper is intended for higher-level reshape/slice transformation patterns that need to tile or bubble slices across `tensor.collapse_shape`. `simplifyCollapseShapeWithRankReducingExtractSlice` integrates with reshape canonicalization by replacing a collapse with an extract slice and, when necessary, a smaller collapse over the sliced tensor.

## Risks
Correctness depends on exact inverse indexing across slice offsets, strides, and collapse reassociation groups. The code deliberately refuses cases already handled by rank-reducing simplification, so pattern ordering matters. Dynamic shapes are represented through `OpFoldResult` and generated affine ops; missed reification or unsupported dynamic cases lead to non-application rather than invalid rewrites.

## Test/build signals
Tests should exercise extract slices of collapse-shape results with static and dynamic dimensions, sliced linearized dimensions, and rank-reducing simplification cases. Build signals include successful compilation against Tensor transform utilities, Affine dialect APIs, and reshape utility helpers.
