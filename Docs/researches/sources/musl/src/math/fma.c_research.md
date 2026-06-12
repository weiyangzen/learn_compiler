# Research: sources/musl/src/math/fma.c

## Purpose
This double-precision source implements fused multiply-add with single-rounding behavior and explicit edge-case handling.

## Important APIs/Data Structures
Functions/symbols: `normalize, mul, fma`. Precision/family: double-precision `fma`. preprocessor constants describe table sizes, polynomial orders, or ABI aliases. Key macros: `ASUINT64, ZEROINFNAN`.

## Control Flow
The function normalizes operands to integer mantissa/exponent records, multiplies wide mantissas, aligns and adds or subtracts the addend, normalizes the exact result, then converts once to the target floating type.

## Dependencies
Direct includes: `stdint.h, float.h, math.h, atomic.h`. Internal/helper references observed: scalbn, a_clz_64.

## Integration Points
exports or defines `normalize, mul, fma`

## Risks
Rounding-mode sensitivity, inexact/invalid exception behavior, signed-zero preservation, and overflow at conversion boundaries are the main regression risks.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run tests under all supported rounding modes and with floating-point exceptions observable. Source size signal: 183 lines, so review depth should match the concentrated numerical surface rather than raw file size.
