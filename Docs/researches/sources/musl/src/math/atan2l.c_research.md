# Research: sources/musl/src/math/atan2l.c

## Purpose
This file implements the public libm function atan2l. It handles domain boundaries, special floating values, argument reduction or transformation, polynomial/rational approximation, and returns results with musl-compatible floating-point exception behavior.

## Important APIs/data structures
Functions: atan2l. Data structures referenced or defined: union ldshape.

## Control flow
The function classifies signs, zeros, infinities, and NaNs, then chooses an atan-based quadrant formula. Normal finite inputs flow through ratio reduction and final sign/quadrant reconstruction. Key branches cover NaN handling, overflow/underflow paths, long-double format branches, argument reduction, classification/sign bit extraction.

## Dependencies
Includes: "libm.h", "__invtrigl.h". Notable external calls/macros visible in the file include fabsl.

## Integration points
Integration is through the public libm API and the shared libm helper layer in libm.h. Callers link this object for the standard math symbol, while helper macros and weak aliases preserve musl ABI behavior.

## Risks
Numerical constants and bit thresholds are fragile; changing them can alter ulp error, exception flags, signed-zero behavior, or NaN propagation. Long-double branches must match the target ABI exactly, or the wrong representation path will compile.

## Test/build signals
Build signals: compile under the target floating-point ABI with libm.h macros available and no missing helper symbols. Test signals: compare special cases for NaN, infinities, signed zero, domain endpoints, and representative finite values against musl/libm conformance expectations, including floating-point exception flags where relevant.
