# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/EmptyOpPatterns.cpp

## Purpose
This file defines canonical rewrite patterns that fold tensor operations whose contents are derived from `tensor.empty`. Since `tensor.empty` has no defined element values, reshape, slice, and concat operations over empty tensors can often be replaced by a new `tensor.empty` with the appropriate shape and encoding.

## Important APIs/data structures
- `populateFoldTensorEmptyPatterns(RewritePatternSet &, bool)` is the exported entry point.
- `FoldEmptyTensorWithReshapeOp<ReshapeOp>` handles both `tensor.expand_shape` and `tensor.collapse_shape`.
- `FoldEmptyTensorWithExtractSliceOp` rewrites rank-preserving or rank-reducing `tensor.extract_slice` over `tensor.empty`.
- `FoldConcatsOfEmpty` rewrites `tensor.concat` when every input is produced by `tensor.empty`.
- Uses `ReifiedRankedShapedTypeDims`, `reifyResultShapes`, `RankedTensorType`, and `EmptyOp::create` to preserve dynamic dimensions and result encodings.

## Control Flow
The reshape pattern checks that the reshape source is `tensor.empty`, optionally requires the empty op to have a single use, reifies the reshape result shape, creates a replacement `tensor.empty`, and inserts a `tensor.cast` if the inferred empty type is not exactly the reshape result type. The extract-slice pattern similarly checks for an empty source and optional single-use constraint, then creates a new empty tensor using the slice result shape and mixed sizes. The concat pattern requires at least one operand, verifies every operand is defined by `tensor.empty`, reifies the concat result shape, and replaces the concat with a result-shaped empty op.

## Dependencies
The implementation depends on Tensor dialect IR and transform declarations plus MLIR pattern matching support. It uses Tensor dialect shape reification, result encodings, and standard `PatternRewriter` replacement APIs. No pass is defined here; consumers include these patterns through the Tensor transform population API.

## Integration Points
`populateFoldTensorEmptyPatterns` installs the patterns into any pass or transform that wants to erase unnecessary operations over empty tensors. The `foldSingleUseOnly` parameter lets callers choose between conservative profitability and broader folding. The replacements integrate with later tensor canonicalization because the new `tensor.empty` exposes a simpler shape producer.

## Risks
Shape reification failure blocks reshape and concat folding, so some legal cases may remain unchanged. The reshape path may introduce a `tensor.cast`, which is correct for type compatibility but can create additional canonicalization work. Folding without `foldSingleUseOnly` can duplicate dynamic shape computation when the original empty op has multiple users.

## Test/build signals
The file should be covered by tensor canonicalization or transform tests that contain `tensor.empty` feeding reshape, extract_slice, and concat. Useful checks include preservation of dynamic sizes, preservation of tensor encoding, rank-reducing extract slices, and the optional single-use behavior. Build coverage comes from any target linking Tensor transform patterns.
