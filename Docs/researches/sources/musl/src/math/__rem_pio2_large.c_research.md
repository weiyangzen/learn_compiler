# Research: sources/musl/src/math/__rem_pio2_large.c

## Purpose
This file implements argument reduction by multiples of pi/2 for trigonometric functions. It computes reduced remainders and quadrant information used by sin, cos, and tan kernels across magnitude ranges and floating formats.

## Important APIs/data structures
Functions: __rem_pio2_large. Tables/arrays: x, init_jk, PIo2.

## Control flow
Inputs are split by magnitude: small and medium cases use direct constants, while large cases delegate to multiword reduction tables. The return value carries the quadrant count and writes reduced high/low parts into the caller-provided output array. Key branches cover long-double format branches, argument reduction.

## Dependencies
Includes: "libm.h".

## Integration points
Integration is internal to libm: public math functions call this helper for range reduction, kernel approximation, classification, sign extraction, or exceptional-result construction.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
