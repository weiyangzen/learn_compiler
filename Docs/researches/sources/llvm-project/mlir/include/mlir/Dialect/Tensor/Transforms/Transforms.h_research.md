# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Transforms/Transforms.h

## Purpose
This header declares public Tensor transformation pattern population functions and helper rewrites used by passes and transform dialect operations.

## Important APIs and Data Structures
Direct rewrite helpers include `replaceExtractSliceWithTiledProducer` and `replaceInsertSlicesWithTiledConsumer`, both returning `FailureOr<TilingResult>`. Pattern population APIs cover folding tensor subsets, vector transfer folding, merging consecutive insert/extract slice pairs, bubbling extract slices, dropping redundant rank expansions, folding reassociative reshapes, bubbling expand-shape, folding `tensor.empty`, decomposing `tensor.concat`, and rewriting tensor ops as constants. Transform helpers include `buildIndependentOp` overloads for `tensor.pad` and `tensor.empty`, plus `getCollapsedExtractSliceInfo` and `getExpandedExtractSliceInfo`.

## Control Flow
Passes or transform ops populate a `RewritePatternSet`, then MLIR's greedy or controlled pattern driver applies the rewrites. Direct helper functions build replacement IR with an `OpBuilder` and return failure when legality or bound analysis is insufficient. Slice info helpers compute transformed offsets, sizes, and strides before callers build replacement `extract_slice` operations.

## Dependencies
The header includes Tensor IR, pattern matching, and view-like interfaces. It depends on tiling interfaces via `TilingResult`, `OpOperand`, `ReassociationIndices`, `OpFoldResult`, and `Range`.

## Integration Points
This is the main C++ API surface behind Tensor transform pass behavior and Tensor transform dialect pattern descriptor ops. It also connects Tensor subset operations to vector transfer optimizations, bufferization-sensitive slice merging, and loop-hoisting preparation for `pad` and `empty`.

## Risks
Many patterns intentionally are not canonicalizations because bufferization is sensitive to Tensor IR structure. Aggressive folding or slice merging can affect aliasing, allocation, and in-place bufferization decisions. Independence rewrites require correct upper-bound computation, especially for loop-dependent dynamic tensor sizes.

## Test and Build Signals
Build signals include successful compilation of passes and transform ops using these declarations. Test signals should cover each pattern population entry point, tiling producer/consumer swaps, `tensor.empty` folding with single-use control, concat decomposition, constant rewriting, and collapsed/expanded extract-slice info computation.
