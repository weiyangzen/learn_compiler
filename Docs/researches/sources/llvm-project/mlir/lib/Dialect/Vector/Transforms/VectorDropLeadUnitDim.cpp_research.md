# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorDropLeadUnitDim.cpp

## Purpose

`VectorDropLeadUnitDim.cpp` defines rewrite patterns that remove non-scalable leading unit dimensions from Vector dialect operations by inserting `vector.shape_cast` operations around equivalent lower-rank operations. It reduces shape noise before later lowerings while preserving original result types where callers still expect them.

## Important APIs/data structures

- Public entry point: `mlir::vector::populateCastAwayVectorLeadingOneDimPatterns(RewritePatternSet &, PatternBenefit)`.
- Public helper: `mlir::vector::castAwayContractionLeadingOneDim(vector::ContractionOp, MaskingOpInterface, RewriterBase &)`.
- Shape helpers: `trimLeadingUnitDims`, `isNonScalableUnitDim`, `areLeadingDimsUnit`, `areLeadingDimsUnitAfterPermutation`, `dropUnitDim`, `dropLeadingUnitDims`, `dropLeadingUnitDims0DIsScalar`, and `permuteVectorType`.
- Transfer helper: `dropUnitDimsFromMask`, using `inferTransferOpMaskType`.
- Pattern coverage includes extract/insert strided slice, `vector.insert`, transfer read/write, contraction, elementwise ops, load-like ops, store-like ops, and `vector.constant_mask`.
- `VectorContractOperandCastPlan` records contraction operand map/permutation/drop decisions.

## Control Flow

The shared helpers first identify leading dimensions whose static size is one and whose scalable flag is false. Patterns then shape-cast vector operands to lower-rank types, rebuild the original operation with adjusted attributes, maps, masks, indices, offsets, sizes, or strides, and shape-cast results back to the original type when needed.

Transfer read/write patterns reject masked ops through `MaskableOpInterface::isMasked()` and rank-zero transfers, verify base/vector element type compatibility, drop leading vector result dimensions, rebuild permutation maps from the trailing results, trim in-bounds attributes, and reshape masks when present. Contraction lowering checks that the accumulator has a leading unit dimension tied to a parallel iterator, drops the corresponding iterator and affine-map dimension, optionally permutes operands so the removable dimension becomes leading, rebuilds the contraction, and remasks/recasts the result. Generic elementwise and load/store templates clone compatible operations with vector operands cast to trimmed types.

## Dependencies

The file depends on Vector dialect IR, vector rewrite/transform headers, vector utilities, indexing utilities, structured op utilities for iterator checks, type utilities, MLIR builders and pattern rewriting, and LLVM helpers such as `Repeated`, `STLExtras`, and `product_of`.

## Integration Points

The integration surface is `populateCastAwayVectorLeadingOneDimPatterns`, which adds all leading-unit-dimension rewrites to a caller-owned `RewritePatternSet`. The separate `castAwayContractionLeadingOneDim` helper exposes the contraction-specific logic to callers that need that rewrite directly. The resulting IR remains in Vector plus supporting dialect operations, primarily through `vector.shape_cast` around rebuilt vector ops.

## Risks

Only non-scalable unit dimensions are safe to drop; treating scalable dimensions as ordinary unit dimensions would change runtime vector shape. Attribute trimming for offsets, sizes, strides, permutation maps, masks, and in-bounds lists must stay aligned with the new rank. Contraction rewriting is especially sensitive because iterator removal, affine-map rewriting, operand permutation, masks, and scalar 0-D results all interact. Some comments still note masked transfer limitations even though mask reshaping code exists in the write path, so behavior around masked transfers should be checked carefully when extending this file.

## Test/build signals

Build signals are successful compilation with Vector dialect, indexing, structured-op, and rewrite-pattern dependencies. Test signals should cover leading-unit removal for slice ops, insert, transfer read/write, contraction with and without masks, elementwise ops, vector load/store variants, masked load/store variants, gather/scatter/expand/compress variants, and constant masks. Negative tests should cover scalable leading dimensions, non-unit leading dimensions, non-parallel contraction iterators, incompatible transfer base element types, and rank-zero cases where the target operation does not allow 0-D vectors.
