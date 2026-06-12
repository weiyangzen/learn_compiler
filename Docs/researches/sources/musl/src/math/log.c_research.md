# Research: sources/musl/src/math/log.c

## Purpose
This double-precision source implements natural logarithm with table-based range reduction and polynomial reconstruction.

## Important APIs/Data Structures
Functions/symbols: `top16, log`. Precision/family: double-precision `log`. preprocessor constants describe table sizes, polynomial orders, or ABI aliases. Key macros: `T, T2, B, A, Ln2hi, Ln2lo, N, OFF`.

## Control Flow
The implementation first classifies exceptional inputs, chooses a numerically stable range or argument reduction path, evaluates internal kernels or polynomial/table approximations, and uses scaling to avoid overflow or cancellation.

## Dependencies
Direct includes: `math.h, stdint.h, libm.h, log_data.h`. Internal/helper references observed: log, log1p, __math_invalid, __math_divzero, asuint64, asdouble.

## Integration Points
exports or defines `top16, log`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 112 lines, so review depth should match the concentrated numerical surface rather than raw file size.
