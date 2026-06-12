# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/FoldTensorSubsetOps.cpp

## Purpose
This file defines patterns and a pass for folding tensor subset operations with vector transfers and for merging consecutive tensor subset operations. The goal is to eliminate redundant `tensor.extract_slice` and `tensor.insert_slice` layers around vector reads/writes and adjacent slice operations.

## Important APIs/data structures
- `populateFoldTensorSubsetIntoVectorTransferPatterns` installs vector transfer folding.
- `populateMergeConsecutiveInsertExtractSlicePatterns` installs consecutive slice merging.
- `populateFoldTensorSubsetOpPatterns` installs both sets.
- `FoldTensorSubsetOpsPass` runs these patterns greedily.
- `TransferReadOfExtractSliceOpFolder` rewrites `vector.transfer_read(tensor.extract_slice(...))`.
- `InsertSliceOfTransferWriteOpFolder` rewrites `tensor.insert_slice(vector.transfer_write(...))`.
- `InsertSliceOfInsertSliceFolder` and `MergeConsecutiveExtractSlice` merge nested insert/extract slices.

## Control Flow
Transfer folding first checks for an extract-slice or transfer-write producer, rejects out-of-bounds transfer dims, masks, and non-unit-stride slices, then resolves indices through slice offsets/strides and expands permutation maps to the original tensor rank. Read folding creates a new transfer read from the slice source and reapplies a vector mask when present. Write folding requires the transfer write to cover the inserted slice, resolves destination indices, and replaces the insert with a transfer write into the insert destination. Consecutive insert and extract patterns use affine `mergeOffsetsSizesAndStrides` to compose slice metadata and replace nested operations with one operation.

## Dependencies
The file depends on Affine dialect utilities, SCF, Tensor, Vector IR and vector utilities, built-in affine maps, greedy pattern rewrite driver, and Tensor pass declarations generated from `Passes.h.inc`. It uses `ParallelCombiningOpInterface` insertion-point handling for parallel insert slices.

## Integration Points
The exported population functions allow other tensor/vector transformation pipelines to reuse the patterns without running the pass. `FoldTensorSubsetOpsPass` integrates as a Tensor transform pass and applies the combined pattern set greedily to an operation. The vector transfer patterns are useful before or after vectorization to expose direct tensor accesses.

## Risks
Masked transfers and non-unit-stride slices are intentionally rejected, so some opportunities are missed. `doesTransferWriteCoverInsertSlice` only handles statically shaped transfers and returns false for dynamic shapes. Consecutive insert folding requires matching composed sizes to avoid needing a copy, and incorrect affine merge assumptions would affect slice semantics.

## Test/build signals
Tests should cover transfer-read/extract-slice folding, transfer-write/insert-slice folding, nested insert-slice and parallel-insert-slice merging, nested extract-slice merging, rejected masks, rejected non-unit strides, and dynamic-shape transfer-write non-folding. Build coverage requires Tensor transforms, Vector dialect, Affine utilities, and pass generation.
