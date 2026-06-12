# Research: sources/llvm-project/mlir/include/mlir/Conversion/TosaToTensor/TosaToTensor.h

## Purpose

`TosaToTensor.h` declares the pass and pattern API for legalizing TOSA operations to Tensor dialect operations.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_TOSATOTENSORPASS`. The public API is `tosa::populateTosaToTensorConversionPatterns(const TypeConverter &, RewritePatternSet *)`.

## Control Flow

Clients provide a type converter and pattern set, populate TOSA-to-Tensor rewrites, and run conversion. The pass lowers TOSA operations with Tensor dialect equivalents.

## Dependencies

Direct dependencies are MLIR pass infrastructure and generated declarations. Semantic dependencies include TOSA, Tensor, type conversion, and rewrite patterns.

## Integration Points

This conversion is part of TOSA legalization pipelines and can run before or beside TOSA-to-Linalg and TOSA-to-Arith depending on operation categories.

## Risks

Type conversion must preserve ranked tensor shapes and element types. Partial lowering must be coordinated with other TOSA conversion passes to avoid leaving unsupported operations.

## Test and Build Signals

Build signals include generated pass declaration compilation. Test signals include TOSA tensor-manipulation operations lowering to Tensor dialect operations with correct shape behavior.
