# Research: sources/musl/src/math/cosf.c

## Purpose
This single-precision source implements cosine using argument reduction and internal trigonometric kernels.

## Important APIs/Data Structures
Functions/symbols: `cosf`. Precision/family: single-precision `cos`. static constants and coefficient/table data are central (18 numeric literals detected).

## Control Flow
The implementation first classifies exceptional inputs, chooses a numerically stable range or argument reduction path, evaluates internal kernels or polynomial/table approximations, and uses scaling to avoid overflow or cancellation.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: __rem_pio2f, FORCE_EVAL.

## Integration Points
exports or defines `cosf`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 78 lines, so review depth should match the concentrated numerical surface rather than raw file size.
