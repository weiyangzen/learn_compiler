# Research: sources/musl/src/math/exp10l.c

## Purpose
This long-double source implements the base-10 exponential, including a small integer-power fast path.

## Important APIs/Data Structures
Functions/symbols: `exp10l`. Precision/family: long-double `exp10`. static constants and coefficient/table data are central (4 numeric literals detected). Key macros: `_GNU_SOURCE`.

## Control Flow
The function splits the argument into integer and fractional parts, uses a small powers-of-ten table for nearby integer exponents, evaluates the fractional part with `exp2`, and falls back to `pow` for larger or exceptional inputs.

## Dependencies
Direct includes: `float.h, math.h, libm.h`. Internal/helper references observed: weak_alias.

## Integration Points
exports or defines `exp10l`; uses `weak_alias` for public compatibility aliases; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 32 lines, so review depth should match the concentrated numerical surface rather than raw file size.
