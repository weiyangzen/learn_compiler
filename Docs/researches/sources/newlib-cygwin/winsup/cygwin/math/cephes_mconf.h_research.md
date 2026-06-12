# Research: sources/newlib-cygwin/winsup/cygwin/math/cephes_mconf.h

## Purpose
Centralizes Cephes math configuration for this runtime subset: machine model flags, constants, errno policy, infinity/NaN definitions, and polynomial-evaluation helpers.

## Important APIs/Data Structures
Defines `MAXNUM*`, `MAXLOG*`, `MINLOG*`, `LOGE2*`, `PI*`, `PIO2*`, `NEGZERO*`, `INFINITY*`, `NAN*`, `_SET_ERRNO`, and inline polynomial evaluators `polevl`, `p1evl`, `polevll`, `p1evll`, `polevlf`, and `p1evlf`.

## Control Flow
Preprocessor configuration selects IEEE-like behavior, optional errno writes, long-double constants for either double-width or extended precision, then provides inline Horner evaluators for double, long double, and float coefficients.

## Dependencies
Includes `<math.h>` and `<errno.h>`. It is directly used by Cephes-derived functions in this file list such as `erfl.c`, `lgammal.c`, `coshl.c`, and `sinhl.c`.

## Integration Points
Acts as the shared contract for Cephes approximations, giving them consistent constants and polynomial helper APIs.

## Risks
Misconfigured precision macros can silently pick double-range constants for long-double code. `_SET_ERRNO` policy affects observable POSIX/libm behavior.

## Test/Build Signals
Compile all Cephes users with warnings enabled and run range tests around overflow thresholds, NaN/infinity handling, and polynomial approximation intervals.
