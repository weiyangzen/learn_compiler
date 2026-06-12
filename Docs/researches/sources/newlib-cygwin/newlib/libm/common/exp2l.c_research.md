# Research: sources/newlib-cygwin/newlib/libm/common/exp2l.c

## Purpose
`exp2l.c` supplies `exp2l` for targets where `long double` is represented as `double`.

## Important APIs/Data Structures
The public API is `long double exp2l(long double x)`. It delegates to `exp2`.

## Control Flow
When `_LDBL_EQ_DBL` is defined, the function returns `exp2(x)`. Otherwise the file contributes no symbol.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and the double `exp2` implementation.

## Integration Points
`exp2l` appears in `%C%_lsrc`; it bridges the long-double API to the shared double exponential code in same-format builds.

## Risks
Overflow, underflow, errno, and rounding behavior all come from `exp2`. Wider long-double targets need a separate implementation.

## Test/Build Signals
Tests should cover integer exponents, fractional exponents, overflow and underflow thresholds, infinities, NaNs, and comparison with `exp2`.
