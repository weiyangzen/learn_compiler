# Research: sources/newlib-cygwin/newlib/libm/common/fdiml.c

## Purpose
`fdiml.c` supplies the positive-difference long-double function on same-format targets.

## Important APIs/Data Structures
The public API is `long double fdiml(long double x, long double y)`. It delegates to `fdim(x, y)`.

## Control Flow
Under `_LDBL_EQ_DBL`, the function returns `fdim(x, y)`. No implementation is produced otherwise.

## Dependencies
The file includes `<math.h>` and `local.h` and depends on `_LDBL_EQ_DBL` plus `fdim`.

## Integration Points
`fdiml` is in `%C%_lsrc` and fills the public C99 long-double API for double-equivalent targets.

## Risks
Overflow, NaN propagation, and errno behavior are inherited from `fdim`. The guard must coordinate with any true long-double implementation.

## Test/Build Signals
Tests should cover `x > y`, `x <= y`, infinities, NaNs, signed zeros, and comparison with `fdim`.
