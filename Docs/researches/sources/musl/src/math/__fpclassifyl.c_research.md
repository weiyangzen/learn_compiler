# Research: sources/musl/src/math/__fpclassifyl.c

## Purpose
This file implements the internal/public classification helper __fpclassifyl. It inspects floating-point bit layouts through musl libm shape macros and returns the standard category or sign result without performing arithmetic conversion.

## Important APIs/data structures
Functions: __fpclassifyl. Data structures referenced or defined: union ldshape.

## Control flow
The control path checks floating-point classes and magnitude thresholds before applying the core approximation or bit extraction. For helper routines, this keeps exception raising and edge-case behavior centralized for callers. Key branches cover NaN handling, long-double format branches, classification/sign bit extraction.

## Dependencies
Includes: "libm.h".

## Integration points
Integration is internal to libm: public math functions call this helper for range reduction, kernel approximation, classification, sign extraction, or exceptional-result construction.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation. Long-double branches must match the target ABI exactly, or the wrong representation path will compile.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
