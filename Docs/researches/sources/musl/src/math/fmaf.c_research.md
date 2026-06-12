# Research: sources/musl/src/math/fmaf.c

## Purpose
This single-precision source implements fused multiply-add with single-rounding behavior and explicit edge-case handling.

## Important APIs/Data Structures
Functions/symbols: `fmaf`. Precision/family: single-precision `fma`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
The function normalizes operands to integer mantissa/exponent records, multiplies wide mantissas, aligns and adds or subtracts the addend, normalizes the exact result, then converts once to the target floating type.

## Dependencies
Direct includes: `fenv.h, math.h, stdint.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `fmaf`

## Risks
Rounding-mode sensitivity, inexact/invalid exception behavior, signed-zero preservation, and overflow at conversion boundaries are the main regression risks.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run tests under all supported rounding modes and with floating-point exceptions observable. Source size signal: 92 lines, so review depth should match the concentrated numerical surface rather than raw file size.
