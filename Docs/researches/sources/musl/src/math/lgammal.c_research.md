# Research: sources/musl/src/math/lgammal.c

## Purpose
This long-double source implements logarithmic gamma wrappers and reentrant sign-reporting gamma kernels.

## Important APIs/Data Structures
Functions/symbols: `__lgammal_r, sin_pi, lgammal`. Precision/family: long-double `lgamma`. static constants and coefficient/table data are central (169 numeric literals detected). Key macros: `_GNU_SOURCE`.

## Control Flow
The wrapper forwards to the sign-reporting kernel when present; the kernel reflects negative arguments, reduces positive inputs toward primary intervals, applies polynomial/rational/Stirling approximations, and records the gamma sign through `signgamp`.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: log, weak_alias.

## Integration Points
exports or defines `__lgammal_r, sin_pi, lgammal`; uses `weak_alias` for public compatibility aliases; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 353 lines, so review depth should match the concentrated numerical surface rather than raw file size.
