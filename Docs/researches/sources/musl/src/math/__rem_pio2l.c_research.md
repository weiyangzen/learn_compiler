# Research: sources/musl/src/math/__rem_pio2l.c

## Purpose
This file implements argument reduction by multiples of pi/2 for trigonometric functions. It computes reduced remainders and quadrant information used by sin, cos, and tan kernels across magnitude ranges and floating formats.

## Important APIs/data structures
Functions: __rem_pio2l. Tables/arrays: tx. Macros/constants: SMALL(u), QUOBITS(x), ROUND1, ROUND2, NX, NY, SMALL(u), QUOBITS(x). Data structures referenced or defined: union ldshape.

## Control flow
Inputs are split by magnitude: small and medium cases use direct constants, while large cases delegate to multiword reduction tables. The return value carries the quadrant count and writes reduced high/low parts into the caller-provided output array. Key branches cover NaN handling, long-double format branches, argument reduction, classification/sign bit extraction.

## Dependencies
Includes: "libm.h".

## Integration points
Integration is internal to libm: public math functions call this helper for range reduction, kernel approximation, classification, sign extraction, or exceptional-result construction.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation. Long-double branches must match the target ABI exactly, or the wrong representation path will compile. Some paths intentionally trigger floating-point exceptions through arithmetic expressions; simplifying them may remove required flags.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
