# Research: sources/llvm-project/mlir/lib/Conversion/ArithToEmitC/ArithToEmitC.cpp

## Purpose
This file implements reusable conversion patterns and dialect interface registration for lowering Arith operations to EmitC operations. It preserves C semantics carefully for signedness, shifts, floating comparisons, boolean truncation, and scalar-only conversion limits.

## Important APIs/data structures
Public APIs are `registerConvertArithToEmitCInterface` and `populateArithToEmitCPatterns`. The file defines `ArithToEmitCDialectInterface`, conversion helpers such as `adaptIntegralTypeSignedness` and `adaptValueType`, and many `OpConversionPattern` classes for constants, comparisons, integer and floating arithmetic, casts, shifts, selects, and integer/floating conversions.

## Control Flow
Interface registration attaches a `ConvertToEmitCPatternInterface` to the Arith dialect. Pattern population first adds EmitC size type conversions, then registers conversion classes. Rewrites convert constants to `emitc.constant`, arithmetic to EmitC arithmetic ops, signed/unsigned compares through signedness-adapted operands, shifts through checked conditional expressions, and ordered/unordered float comparisons through explicit NaN checks. Integer arithmetic may cast to unsigned when no signed-wrap guarantee exists to avoid C undefined behavior.

## Dependencies
The file depends on Arith, EmitC IR, EmitC type conversion helpers, the ConvertToEmitC interface, MLIR builtin attributes/types, and dialect conversion infrastructure.

## Integration Points
The pattern population function is used by the standalone pass in `ArithToEmitCPass.cpp` and by generic convert-to-EmitC pipelines through the registered dialect interface. It relies on `TypeConverter` support for EmitC size-related types and `emitc::isSupported*Type` checks.

## Risks
Vector and tensor support is intentionally limited in several conversions, especially `cmpf`, `negf`, and casts. Float-to-i1 is rejected because C boolean conversion does not match Arith truncation semantics. Nondefault rounding modes for floating casts are rejected. Shift lowering emits runtime guards and poison refinements; semantic regressions are possible if C code generation changes how `emitc.expression` or `emitc.conditional` is printed. Signedness adaptation is central and easy to break for pointer-wide types.

## Test/build signals
Tests should cover signed and unsigned integer casts, truncation to i1, signed overflow flags, pointer-wide types, ordered/unordered float compares with NaN behavior, unsupported vector/tensor diagnostics, shift overflow guards, and float/integer cast rejections. Build signals include successful compilation and linking of `MLIRArithToEmitC`.
