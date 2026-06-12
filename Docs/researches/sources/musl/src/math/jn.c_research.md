# Research: sources/musl/src/math/jn.c

## Purpose
This double-precision source implements integer-order Bessel functions `jn` and `yn`.

## Important APIs/Data Structures
Functions/symbols: `jn, yn`. Precision/family: double-precision `jn`. static constants and coefficient/table data are central (34 numeric literals detected).

## Control Flow
The code splits small, medium, and asymptotic ranges, evaluates rational polynomial approximations, uses sine/cosine phases for large arguments, and handles invalid, zero, and infinite inputs explicitly.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: log, sqrt, fabs, GET_HIGH_WORD, EXTRACT_WORDS.

## Integration Points
exports or defines `jn, yn`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 280 lines, so review depth should match the concentrated numerical surface rather than raw file size.
