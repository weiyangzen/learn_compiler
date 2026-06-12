# Research: sources/musl/src/math/__polevll.c

## Purpose
This file implements a long-double polynomial evaluator used by libm approximations. It provides a compact helper for evaluating coefficient arrays in numerically sensitive long-double code.

## Important APIs/data structures
Functions: __polevll, __p1evll.

## Control flow
The control path checks floating-point classes and magnitude thresholds before applying the core approximation or bit extraction. For helper routines, this keeps exception raising and edge-case behavior centralized for callers. Key branches cover long-double format branches, polynomial evaluation.

## Dependencies
Includes: "libm.h".

## Integration points
Integration is internal to libm: public math functions call this helper for range reduction, kernel approximation, classification, sign extraction, or exceptional-result construction.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation. Long-double branches must match the target ABI exactly, or the wrong representation path will compile.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
