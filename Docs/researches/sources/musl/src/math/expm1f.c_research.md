# Research: sources/musl/src/math/expm1f.c

## Purpose
This single-precision source implements `exp(x)-1` with cancellation-aware small-argument handling.

## Important APIs/Data Structures
Functions/symbols: `expm1f`. Precision/family: single-precision `expm1`. static constants and coefficient/table data are central (45 numeric literals detected).

## Control Flow
The function separates tiny, moderate, and large arguments so that small values avoid cancellation, reduced arguments are reconstructed with correction terms, and overflow/underflow boundaries raise the expected floating-point signals.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: exp, log, FORCE_EVAL.

## Integration Points
exports or defines `expm1f`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 110 lines, so review depth should match the concentrated numerical surface rather than raw file size.
