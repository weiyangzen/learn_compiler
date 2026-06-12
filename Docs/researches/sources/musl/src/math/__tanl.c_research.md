# Research: sources/musl/src/math/__tanl.c

## Purpose
This file implements the internal __tanl trigonometric kernel. It evaluates polynomial approximations on already-reduced arguments and is intended to be called by public sin/cos/tan-family functions after range reduction.

## Important APIs/data structures
Functions: __tanl. Macros/constants: RPOLY(w), VPOLY(w), RPOLY(w), VPOLY(w).

## Control flow
The control path checks floating-point classes and magnitude thresholds before applying the core approximation or bit extraction. For helper routines, this keeps exception raising and edge-case behavior centralized for callers. Key branches cover long-double format branches, argument reduction, polynomial evaluation.

## Dependencies
Includes: "libm.h". Notable external calls/macros visible in the file include fabsl.

## Integration points
Integration is internal to libm: public math functions call this helper for range reduction, kernel approximation, classification, sign extraction, or exceptional-result construction.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation. Long-double branches must match the target ABI exactly, or the wrong representation path will compile. Some paths intentionally trigger floating-point exceptions through arithmetic expressions; simplifying them may remove required flags.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
