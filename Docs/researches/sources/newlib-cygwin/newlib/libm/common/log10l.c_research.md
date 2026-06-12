# Research: sources/newlib-cygwin/newlib/libm/common/log10l.c

## Purpose
`log10l.c` supplies the base-10 long-double logarithm for same-format targets.

## Important APIs/Data Structures
The public API is `long double log10l(long double x)`. It delegates to `log10`.

## Control Flow
The wrapper returns `log10(x)` when `_LDBL_EQ_DBL` is defined. No body is produced for targets with wider long double.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `log10`.

## Integration Points
It is in `%C%_lsrc` and exposes the public `log10l` symbol in same-format configurations.

## Risks
Domain, pole, errno, and precision behavior are inherited from `log10`. Guard errors can leave symbol collisions or gaps.

## Test/Build Signals
Tests should cover powers of ten, values near 1, zero, negatives, subnormals, infinities, NaNs, and comparison with `log10`.
