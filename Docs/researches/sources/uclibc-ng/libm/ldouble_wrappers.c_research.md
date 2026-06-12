# Research: sources/uclibc-ng/libm/ldouble_wrappers.c

## Purpose
This file provides long-double entry points that wrap the double or complex-double implementation when uClibc-ng is built without distinct long-double math. It keeps ABI-visible `*l` symbols available while routing computation through existing double-precision functions.

## Important APIs/Data Structures
Exports detected here include `cargl`, `fmal`, `frexpl`, `ldexpl`, `modfl`, `nexttowardl`, `remquol`, `scalblnl`, `scalbnl and macro-generated wrappers for additional long-double names. Includes: features.h`, `math.h`, `complex.h. Wrapper macros defined in the file: WRAPPER1`, `WRAPPER2`, `int_WRAPPER1`, `long_WRAPPER1`, `long_long_WRAPPER1. Representative wrapper invocations include func`, `func`, `func`, `func`, `func`, `asinh`, `atan`, `cbrt`, `ceil`, `copysign`, `cos`, `erfc`.

## Control Flow
The control flow is macro-generated: each wrapper converts long-double arguments to the narrower backing type, calls the corresponding double/complex implementation, and converts the result back to long double or the required integer type. Conditional compilation around feature macros controls which wrappers are emitted.

## Dependencies
The file depends on `<features.h>`, `<math.h>`, `and <complex.h>` for public declarations and type support. It also depends on the linked presence of the underlying double-precision math symbols used by the macro expansions.

## Integration Points
This is an ABI bridge inside libm. Applications call long-double APIs, and this file supplies them in configurations where `long double` does not have a separate implementation. It integrates with the generic libm symbol set and with build-time feature choices about long-double math support.

## Risks
The principal risk is precision and semantic mismatch: callers see long-double symbols, but calculations may be rounded through double precision. Wrapper macros also need to preserve errno/fenv behavior and special values in the same way as the underlying double functions.

## Test/Build Signals
Build signals include all expected `*l` symbols resolving when distinct long-double math is disabled. Runtime tests should compare wrapper behavior for NaN, infinities, signed zero, errno/fenv side effects, and representative precision-sensitive values against the documented uClibc-ng configuration expectations.
