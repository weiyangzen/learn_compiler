# Research: sources/llvm-project/mlir/include/mlir/Conversion/TosaToArith/TosaToArith.h

## Purpose

`TosaToArith.h` declares the TOSA-to-Arith pass and pattern-population APIs.

## Important APIs and Data Structures

The generated pass declaration is selected with `GEN_PASS_DECL_TOSATOARITHPASS`. Pattern APIs are `tosa::populateTosaToArithConversionPatterns(RewritePatternSet *)` and `tosa::populateTosaRescaleToArithConversionPatterns(RewritePatternSet *, bool include32Bit = false)`.

## Control Flow

Clients populate rewrite patterns for general TOSA-to-Arith conversion and optionally populate rescale-specific patterns. The pass option `include-apply-rescale` controls whether `tosa.apply_rescale` is lowered in a given invocation, and `use-32-bit` biases rescale lowering toward 32-bit operations.

## Dependencies

The header includes `mlir/Pass/Pass.h` and generated declarations. Semantic dependencies include TOSA operations, Arith dialect operations, and rewrite pattern infrastructure.

## Integration Points

This conversion is one step in TOSA lowering pipelines, often paired with TOSA-to-Tensor, TOSA-to-SCF, or TOSA-to-Linalg conversions depending on operation class.

## Risks

Rescale lowering is numerically sensitive, especially around rounding, saturation, and bit width selection. Preserving `apply_rescale` until a later final invocation may be intentional, so pass placement matters.

## Test and Build Signals

Build signals include generated pass declarations and pattern implementation linkage. Test signals include TOSA arithmetic operations and apply-rescale variants lowering to correct Arith IR under both 32-bit and non-32-bit options.
