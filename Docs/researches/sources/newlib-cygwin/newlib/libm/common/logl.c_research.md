# Research: sources/newlib-cygwin/newlib/libm/common/logl.c

## Purpose
`logl.c` supplies the natural logarithm long-double symbol for double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double logl(long double x)`. It delegates to `log`.

## Control Flow
When `_LDBL_EQ_DBL` is defined, the wrapper returns `log(x)`. Otherwise no implementation is emitted.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `log`.

## Integration Points
It is listed in `%C%_lsrc` and supplies the public `logl` symbol by reusing the double implementation where appropriate.

## Risks
Domain and pole behavior are inherited from `log`. Using this wrapper on a wider long-double target would lose precision and range.

## Test/Build Signals
Tests should cover values near 1, zero, negatives, subnormals, infinities, NaNs, and comparison with `log`.
