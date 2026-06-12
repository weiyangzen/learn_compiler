# Research: sources/musl/src/math/erfl.c

## Purpose
This long-double source implements the error function and complementary error function over several approximation intervals.

## Important APIs/Data Structures
Functions/symbols: `erfl, erfcl, erfc1, erfc2`. Precision/family: long-double `erf`. static constants and coefficient/table data are central (163 numeric literals detected).

## Control Flow
The implementation dispatches by `|x|`: a small-argument rational approximation, a near-one rational approximation, two asymptotic `erfc` regions, and explicit infinity/NaN/tail handling.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: exp, sqrt.

## Integration Points
exports or defines `erfl, erfcl, erfc1, erfc2`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 353 lines, so review depth should match the concentrated numerical surface rather than raw file size.
