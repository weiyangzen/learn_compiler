# Research: sources/musl/src/math/fmal.c

## Purpose
This long-double source implements fused multiply-add with single-rounding behavior and explicit edge-case handling.

## Important APIs/Data Structures
Functions/symbols: `fmal, dd_add, add_adjusted, add_and_denormalize, dd_mul`. Precision/family: long-double `fma`. preprocessor constants describe table sizes, polynomial orders, or ABI aliases. Key macros: `LASTBIT, SPLIT, LASTBIT, SPLIT`.

## Control Flow
The function normalizes operands to integer mantissa/exponent records, multiplies wide mantissas, aligns and adds or subtracts the addend, normalizes the exact result, then converts once to the target floating type.

## Dependencies
Direct includes: `libm.h, fenv.h`. Internal/helper references observed: scalbnl.

## Integration Points
exports or defines `fmal, dd_add, add_adjusted, add_and_denormalize, dd_mul`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
Rounding-mode sensitivity, inexact/invalid exception behavior, signed-zero preservation, and overflow at conversion boundaries are the main regression risks.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run tests under all supported rounding modes and with floating-point exceptions observable. Source size signal: 293 lines, so review depth should match the concentrated numerical surface rather than raw file size.
