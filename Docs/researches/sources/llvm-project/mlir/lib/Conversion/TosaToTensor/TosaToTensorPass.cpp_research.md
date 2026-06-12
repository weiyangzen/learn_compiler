# Research: sources/llvm-project/mlir/lib/Conversion/TosaToTensor/TosaToTensorPass.cpp

## Purpose
This file defines the pass wrapper that legalizes selected TOSA tensor manipulation operations to the Tensor and Arith dialects.

## Important APIs/data structures
The pass class is `TosaToTensor`, derived from generated `impl::TosaToTensorPassBase`. It uses `TypeConverter`, `populateTosaTypeConversion`, `populateTosaToTensorConversionPatterns`, `ConversionTarget`, and `applyPartialConversion`.

## Control Flow
`runOnOperation` marks `tosa::ConcatOp`, `tosa::ReshapeOp`, `tosa::SliceOp`, and `tosa::PadOp` illegal, marks Arith and Tensor legal, installs TOSA type conversions and tensor conversion patterns, then applies partial conversion to the current operation. Failure is signaled if any illegal op remains.

## Dependencies
The pass depends on Arith, Tensor, TOSA IR, TOSA transform declarations, pattern rewriting, and dialect conversion.

## Integration Points
This pass is typically used with broader TOSA lowering pipelines to handle tensor-shape operations that are not converted by the generic Linalg pass.

## Risks
Only four TOSA ops are targeted. Unknown and unrelated operations are not explicitly marked legal here, so legality is controlled by dialect conversion target defaults plus the marked dialects and illegal ops.

## Test/build signals
Tests should verify successful conversion of each targeted op, failure on unmatched illegal forms such as non-constant slice metadata, and correct use of TOSA type conversion for result types.
