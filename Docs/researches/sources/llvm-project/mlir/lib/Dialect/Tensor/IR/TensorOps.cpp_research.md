# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/IR/TensorOps.cpp

## Purpose

This file implements the core Tensor dialect operation behavior: builders, verifiers, folders, canonicalization patterns, result-shape reification, and selected dialect-wide canonicalizers. It is the implementation hub behind `tensor.cast`, `tensor.concat`, `tensor.dim`, `tensor.empty`, element extraction/insertion, `tensor.generate`, reshapes, slice ops, `tensor.pad`, gather/scatter, `tensor.splat`, and helper utilities for mixed static/dynamic tensor sizes.

## Important APIs/data structures

- `TensorDialect::materializeConstant` materializes tensor constants through `arith::ConstantOp` or `complex::ConstantOp`.
- Shape helpers include `tensor::getMixedSize`, `tensor::getMixedSizes`, `tensor::getOrCreateDestination`, `tensor::getOrCreateDestinations`, `tensor::isSameTypeWithoutEncoding`, local `getDroppedDims`, and `foldDynamicToStaticDimSizes`.
- Cast helpers include `preservesStaticInformation`, `canFoldIntoConsumerOp`, `canFoldIntoProducerOp`, `hasFoldableTensorCastOperand`, `getUpdatedOperandsAfterCastOpFolding`, and `foldTensorCast`.
- Op-specific APIs include `ConcatOp::inferResultType`, `ConcatOp::decomposeOperation`, `ConcatOp::reifyResultShapes`, `ExtractSliceOp::inferResultType`, `ExtractSliceOp::inferCanonicalRankReducedResultType`, `ExtractSliceOp::rankReduceIfNeeded`, `createCanonicalRankReducingExtractSliceOp`, `InsertSliceOp`/`ParallelInsertSliceOp` builders, `PadOp::inferResultType`, `PadOp::getPaddedDims`, `PadOp::getConstantPaddingValue`, `GatherOp::inferResultType`, and `SplatOp::reifyResultShapes`.
- Data structures are mostly `RankedTensorType`, `TensorType`, `SmallVector<OpFoldResult>`, `DenseI64ArrayAttr`, `ReassociationIndices`, `AffineMap`, `ReifiedRankedShapedTypeDims`, and `llvm::SmallBitVector`.

## Control flow

The file is organized by operation. Each section generally defines result naming, builders, verification, folding, canonicalization patterns, and shape reification. Shared helpers appear before the op sections, and generated TableGen method definitions are included at the end.

For shape-sensitive ops, the flow is: decompose mixed static/dynamic operands, infer or verify result type, reject invalid rank reduction or out-of-bounds slice configuration, then expose folding/canonicalization hooks. Slice ops use shared verification helpers such as `isRankReducedType`, `verifyInBoundsSlice`, and `produceSliceErrorMsg`; pad and concat build affine expressions for dynamic result extents; reshape ops delegate much of the reassociation legality to reshape utility functions.

Canonicalization flow is pattern-driven. Examples include folding chained tensor casts/bitcasts, replacing single-input `tensor.concat`, pushing static information into concat operands/results, folding `dim` through casts/destination-style ops/reshapes, promoting constant dynamic `tensor.empty` or `tensor.generate` sizes into static types, folding extract/insert slice round trips, combining pad chains, and folding tensor casts into generic destination-style producers.

## Dependencies

The implementation depends on Affine and Arith dialect utilities for folded affine apply/min/max and constants, Complex constants, Linalg relayout interfaces, tensor dialect declarations, reshape/static-value/indexing verification utilities, IR builders and pattern infrastructure, destination-style/loop/view-like interfaces, integer range inference, and LLVM ADTs.

## Integration points

- The public Tensor dialect op classes and interfaces are defined in included headers and generated `.inc` files.
- Canonicalizers registered on individual ops are consumed by MLIR canonicalization passes.
- `TensorDialect::getCanonicalizationPatterns` exposes a dialect-wide pattern for folding tensor casts into destination-style ops.
- Shape reification methods feed passes and interfaces that need tensor result dimensions.
- `ConcatOp::decomposeOperation` is reused by the tensor transform pattern implementation that lowers concat to empty plus insert slices.
- Helper functions such as `createCanonicalRankReducingExtractSliceOp` and `createCanonicalRankReducingInsertSliceOp` are utility entry points for other Tensor dialect code.

## Risks

- Rank-reduction behavior is intentionally ambiguous in some cases; helpers choose canonical dropped unit dimensions, so changes can alter printed types or pattern matching.
- Mixed `OpFoldResult` handling is easy to break when static sentinels, dynamic values, and constant index values are interchanged.
- Slice verification must stay aligned between extract, insert, and parallel insert slice; mismatches could admit invalid IR or reject valid rank-reduced IR.
- Pad folding has multiple preconditions around nofold, low/high padding, constant padding value, and region cloning; weakening these checks risks semantic changes.
- Cast folding deliberately reasons about static information preservation. Reversing source/destination checks can create invalid or less precise IR.
- Some folds mutate operands in place and return the current result, so callers rely on canonicalization infrastructure to reprocess affected ops.

## Test/build signals

Build signals include successful compilation of `MLIRTensorDialect` and generated `TensorOps.cpp.inc` integration. Behavioral signals should come from MLIR Tensor dialect verifier, canonicalizer, and folding tests that cover concat shape inference/decomposition, dim folding, empty/generate static promotion, reshape reassociation, extract/insert slice rank reduction and bounds, pad folds, gather/scatter verification, and splat folding.
