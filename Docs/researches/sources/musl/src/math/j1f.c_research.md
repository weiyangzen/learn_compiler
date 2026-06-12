# Research: sources/musl/src/math/j1f.c

## Purpose
This single-precision source implements order-one Bessel functions `j1` and `y1`.

## Important APIs/Data Structures
Functions/symbols: `common, j1f, y1f, ponef, qonef`. Precision/family: single-precision `j1`. static constants and coefficient/table data are central (276 numeric literals detected). Key macros: `_GNU_SOURCE`.

## Control Flow
The code splits small, medium, and asymptotic ranges, evaluates rational polynomial approximations, uses sine/cosine phases for large arguments, and handles invalid, zero, and infinite inputs explicitly.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `common, j1f, y1f, ponef, qonef`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 310 lines, so review depth should match the concentrated numerical surface rather than raw file size.
