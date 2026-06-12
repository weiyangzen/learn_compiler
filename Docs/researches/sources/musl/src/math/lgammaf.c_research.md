# Research: sources/musl/src/math/lgammaf.c

## Purpose
This single-precision source implements logarithmic gamma wrappers and reentrant sign-reporting gamma kernels.

## Important APIs/Data Structures
Functions/symbols: `lgammaf`. Precision/family: single-precision `lgamma`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
The wrapper forwards to the sign-reporting kernel when present; the kernel reflects negative arguments, reduces positive inputs toward primary intervals, applies polynomial/rational/Stirling approximations, and records the gamma sign through `signgamp`.

## Dependencies
Direct includes: `math.h, libm.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `lgammaf`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 7 lines, so review depth should match the concentrated numerical surface rather than raw file size.
