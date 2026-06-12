# Research: sources/newlib-cygwin/newlib/libm/common/fmaxl.c

## Purpose
`fmaxl.c` supplies the long-double maximum function for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double fmaxl(long double x, long double y)`. It delegates to `fmax`.

## Control Flow
Under `_LDBL_EQ_DBL`, it returns `fmax(x, y)`. No implementation is emitted for distinct long-double formats.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `fmax`.

## Integration Points
It is listed in `%C%_lsrc` and supplies a C99 comparison helper for same-format long-double configurations.

## Risks
NaN-selection rules and signed-zero ordering are inherited from `fmax`. Guard mismatch can duplicate a true long-double implementation.

## Test/Build Signals
Tests should cover ordered pairs, NaNs in either operand, signed zeros, infinities, and parity with `fmax`.
