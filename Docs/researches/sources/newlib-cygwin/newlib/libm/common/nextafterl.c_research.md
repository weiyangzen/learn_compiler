# Research: sources/newlib-cygwin/newlib/libm/common/nextafterl.c

## Purpose
`nextafterl.c` supplies the adjacent-representable long-double stepping function for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double nextafterl(long double x, long double y)`. It delegates to `nextafter(x, y)`.

## Control Flow
When `_LDBL_EQ_DBL` is defined, the function returns the next double-representable value from `x` toward `y`. No implementation is emitted for distinct long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `nextafter`.

## Integration Points
It is listed in `%C%_lsrc` and supplies the public stepping API where long double and double have the same format.

## Risks
Overflow, underflow, signed-zero, and NaN behavior are inherited from `nextafter`. Wider long-double targets need a true long-double stepping implementation.

## Test/Build Signals
Tests should cover stepping from zero, adjacent finite values, overflow, underflow, equality, infinities, NaNs, and comparison with `nextafter`.
