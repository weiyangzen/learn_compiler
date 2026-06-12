# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/DropRedundantRankExpansionPatterns.cpp

## Purpose

This file defines patterns that remove redundant rank expansion around `tensor.insert_slice` and `tensor.extract_slice` when the expansion only adds unit dimensions that are immediately dropped again.

## Important APIs/data structures

- `DropRedundantRankExpansionOnExtractSliceOfInsertSlice` rewrites an extract-slice of a rank-expanding insert-slice.
- `DropRedundantRankExpansionOnInsertSliceOfExtractSlice` rewrites an insert-slice directly fed by an extract-slice.
- Both patterns use `getDroppedDims`, `isCastLikeInsertSliceOp`, mixed offsets/sizes/strides, and `llvm::SmallBitVector`.
- `populateDropRedundantInsertSliceRankExpansionPatterns` registers both patterns.

## Control flow

The extract-of-insert pattern checks that the extract drops dimensions, the source is an insert-slice, inserted expanded dimensions are a subset of extracted dropped dimensions, the insert has one use, and the insert is cast-like. It then removes the expanded dimensions from offsets/sizes/strides and extracts directly from the insert source, erasing the insert.

The insert-of-extract pattern requires the insert source to be an extract-slice with one use and the insert to be cast-like. It then scans extract dropped dims against insert dropped dims to ensure the inserted unit dimensions can be matched by dimensions dropped by the extract. On success, it replaces the insert with an extract-slice from the original source and erases the old extract.

## Dependencies

The file depends on affine view-like interface utilities, Tensor IR, Tensor transform declarations, Tensor utils, builtin tensor types, op definitions, and pattern rewriting.

## Integration points

- The pattern population function is used by Tensor transform ops and any pass that wants this cleanup.
- It relies on Tensor utility classification of cast-like insert-slice operations.
- It prepares IR for simpler slice canonicalization and bufferization by eliminating rank-expansion round trips.

## Risks

- The matching of dropped dimensions is order-sensitive and must preserve the intended rank-reduction pattern.
- Both patterns erase producer ops after checking one-use; missing one-use checks would break multi-user IR.
- `isCastLikeInsertSliceOp` is a semantic guard; if its definition changes, these patterns may become more or less aggressive.
- The comments contain examples with unit dimensions, but dynamic sizes or non-canonical rank reductions may be harder to reason about.

## Test/build signals

Build signal is successful compilation into `MLIRTensorTransforms`. Test signals should include extract-of-insert and insert-of-extract rank-expansion elimination, subset dropped-dim cases, multi-use non-rewrites, non-cast-like insert-slice non-rewrites, and preservation of offsets/sizes/strides after dimension filtering.
