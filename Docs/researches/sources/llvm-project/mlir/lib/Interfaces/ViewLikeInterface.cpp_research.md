# Research: sources/llvm-project/mlir/lib/Interfaces/ViewLikeInterface.cpp

## Purpose
This file implements shared verification and assembly helpers for MLIR view-like operations, especially operations that carry mixed static/dynamic offsets, sizes, strides, and scalable index flags.

## Important APIs/data structures
Important APIs include `verifyListOfOperandsOrIntegers`, `verifyInBoundsSlice`, `detail::verifyOffsetSizeAndStrideOp`, `printDynamicIndexList`, `parseDynamicIndexList`, `detail::sameOffsetsSizesAndStrides`, and `detail::getNumDynamicEntriesUpToIdx`. Key types are `OffsetSizeAndStrideOpInterface`, `SliceBoundsVerificationResult`, `OpFoldResult`, `DenseI64ArrayAttr`, `DenseBoolArrayAttr`, and `AsmParser::Delimiter`.

## Control Flow
Verification first checks that static arrays have expected ranks and that dynamic operands match the number of dynamic sentinels. Slice verification ignores dynamic source dims, dynamic offsets, sizes, or strides, but rejects static offsets outside the source shape and static last positions that exceed the source shape. Offset/size/stride verification also validates mixed-rank consistency and non-negative static offsets/sizes. Printing emits delimited lists, substituting SSA values for dynamic sentinels and wrapping scalable entries in square brackets. Parsing mirrors that syntax and records integer sentinels, dynamic operands, optional types, and scalable flags.

## Dependencies
The file depends on `mlir/Interfaces/ViewLikeInterface.h` and generated interface definitions from `ViewLikeInterface.cpp.inc`. It uses MLIR shaped type utilities, operation diagnostics, and op assembly parser/printer APIs.

## Integration Points
View-like dialect operations use the verification helper through `OffsetSizeAndStrideOpInterface` and reuse the dynamic index list parser/printer in custom assembly formats. Transformations can compare slices through `sameOffsetsSizesAndStrides`.

## Risks
`verifyInBoundsSlice` only proves errors for fully static pieces, so dynamic out-of-bounds cases remain unchecked until later. Parser and printer must stay in sync for scalable index spelling. `verifyOffsetSizeAndStrideOp` supports a special single-offset form when `maxRanks[0] == 1`; callers must supply correct rank metadata.

## Test/build signals
Tests should cover static and dynamic offsets/sizes/strides, scalable list syntax, delimiter variants, rank mismatches, negative static values, and static out-of-bounds slices. Build signals include successful generation and compilation of `ViewLikeInterface.cpp.inc`.
