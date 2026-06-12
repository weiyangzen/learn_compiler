# Research: sources/musl/src/math/__invtrigl.h

## Purpose
This header declares shared libm helpers for __invtrigl. It lets related long-double inverse-trigonometric implementations share constants or helper prototypes without exposing them as public math APIs.

## Important APIs/data structures
Macros/constants: pio2_hi, pio2_lo.

## Control flow
There is no runtime control flow in this header; consumers include it to obtain declarations, macros, structures, or static table initializers. Build-time inclusion order and exact table shape are therefore the meaningful flow constraints. Key branches cover argument reduction.

## Dependencies
Includes: <features.h>.

## Integration points
Integration is internal to libm: public math functions call this helper for range reduction, kernel approximation, classification, sign extraction, or exceptional-result construction.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
