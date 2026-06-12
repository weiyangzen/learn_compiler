# Research: sources/llvm-project/mlir/lib/Conversion/TosaToArith/TosaToArith.cpp

## Purpose
This file provides rewrite patterns that lower selected TOSA operations into the Arith dialect. It handles `tosa.const` by replacing it with `arith.constant`, and optionally lowers `tosa.apply_scale` into integer arithmetic suitable for rescale-style quantized computations.

## Important APIs/data structures
The main pattern classes are `ConstOpConverter`, `ApplyScaleGenericOpConverter`, and `ApplyScale32BitOpConverter`. Helpers such as `matchContainerType`, `getConstantAttr`, and `getConstantValue` build scalar or shaped integer constants that match tensor containers. The exported APIs are `mlir::tosa::populateTosaToArithConversionPatterns` and `mlir::tosa::populateTosaRescaleToArithConversionPatterns`.

## Control Flow
`ConstOpConverter` is direct: it replaces the TOSA op with `arith::ConstantOp` carrying the same values. The generic apply-scale lowering accepts single- or double-round mode, extends inputs to 64-bit, multiplies, applies rounding, shifts, and truncates to 32 bits. The 32-bit lowering has higher benefit when enabled, uses `arith::MulSIExtendedOp` to split high/low multiplication parts, handles shifts around the 32-bit boundary, and truncates to the final type when needed.

## Dependencies
The file depends on TOSA IR, Arith IR, MLIR pattern rewriting, and type utility helpers such as `getElementTypeOrSelf`.

## Integration Points
Pass code in `TosaToArithPass.cpp` calls the population functions. `tosa.apply_scale` is also emitted by other TOSA lowerings, including Linalg rescale and average pooling paths, so this file is part of the larger quantization cleanup route.

## Risks
The lowering is sensitive to signedness, bit width, and exact TOSA rounding semantics. The 32-bit path only applies when the input element width is at most 32 bits, so ordering and pattern benefit matter. Unsupported rounding modes intentionally fail to match.

## Test/build signals
Build coverage comes through the `MLIRTosaToArith` conversion library. Useful tests should include scalar and tensor constants, single and double rounding, shifts below/equal/above 32, non-i32 result truncation, and fallback to the generic 64-bit path when 32-bit lowering is not valid.
