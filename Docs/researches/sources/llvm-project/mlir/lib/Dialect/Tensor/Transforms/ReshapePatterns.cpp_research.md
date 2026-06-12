# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/ReshapePatterns.cpp

## Purpose
This file provides Tensor dialect rewrite patterns and helper functions for simplifying reassociative reshapes and moving `tensor.extract_slice` across `tensor.expand_shape` or `tensor.collapse_shape`. It targets rank-reduction cleanup, cancellation of inverse slice/reshape forms, and more fusible producer-consumer shapes.

## Important APIs/data structures
- `populateReassociativeReshapeFoldingPatterns`, `populateBubbleUpExpandShapePatterns`, and `populateBubbleUpExtractSliceOpPatterns` are the public pattern registration entry points.
- `getCollapsedExtractSliceInfo` computes slice parameters for extracting from the collapsed source of an expand-shape.
- `getExpandedExtractSliceInfo` computes slice parameters for extracting from the expanded source of a collapse-shape.
- Pattern structs include `FoldExpandOfRankReducingExtract`, `FoldUnPaddingCollapseIntoExtract`, `FoldInsertOfRankReducingInsert`, `FoldPaddingExpandIntoInsert`, `BubbleUpExpandThroughParallelCollapse`, `BubbleUpExtractSliceThroughExpandShape`, and `BubbleUpExtractSliceThroughCollapseShape`.

## Control Flow
The folding patterns recognize cancellation forms such as `expand_shape(extract_slice)`, `insert_slice(collapse_shape)`, and simple unit-dimension padding or unpadding reshapes, then replace them with slice or insert operations over the original source. `BubbleUpExpandThroughParallelCollapse` verifies compatible reassociation groups between collapse and expand, constructs new reassociation lists and dynamic/static sizes, and swaps reshape order while eliding no-op reshape stages. The extract-slice bubble-up patterns verify unit stride and contiguity constraints, compute new offsets/sizes/strides with affine linearization or delinearization, create a slice on the original reshape source, and then recreate the reshape on the sliced value.

## Dependencies
The file depends on Affine dialect operations, arithmetic utilities, Tensor IR and transform declarations, `PatternMatch`, `ValueBoundsOpInterface`, and LLVM range utilities. It relies on reshape reassociation indices, static value helpers such as `isOneInteger` and `getConstantIntValue`, Tensor mixed sizes, and affine linearize/delinearize ops.

## Integration Points
These patterns are consumed by Tensor canonicalization and transform pipelines that want slices closer to producers or simpler reshape chains. The exported slice-info helpers can be reused by other transformations that need to reason about contiguity across reassociation groups. The patterns interact directly with `tensor::InsertSliceOp`, `tensor::ParallelInsertSliceOp`, `tensor::ExtractSliceOp`, `tensor::ExpandShapeOp`, and `tensor::CollapseShapeOp`.

## Risks
The slice-bubbling logic is intentionally conservative because non-contiguous slices through collapsed dimensions may require multiple slices and concat, which this file does not generate. Dynamic offsets and sizes are only accepted when the code can prove contiguous representation, often through static shape restrictions or affine divisibility checks. Incorrect reassociation or rank-reduction assumptions could change element order, so the failure paths are important to preserve.

## Test/build signals
Tests should cover each populate function with rank-reducing extraction, unit-dimension padding/unpadding, nested insert and reshape cancellation, parallel collapse/expand swapping, extract-slice through expand, extract-slice through collapse, dynamic offsets/sizes that are accepted, and non-contiguous rejected cases. Build coverage requires Tensor transform users to link Affine and ValueBounds support.
