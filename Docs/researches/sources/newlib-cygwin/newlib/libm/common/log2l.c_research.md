# Research: sources/newlib-cygwin/newlib/libm/common/log2l.c

## Purpose
`log2l.c` supplies the base-2 long-double logarithm symbol when `long double` is equivalent to `double`.

## Important APIs/Data Structures
The public API is `long double log2l(long double x)`. It delegates to `log2`.

## Control Flow
When `_LDBL_EQ_DBL` is defined, the wrapper returns `log2(x)`. The file emits no implementation for other long-double formats.

## Dependencies
The file includes `<math.h>` and `local.h`, and depends on `_LDBL_EQ_DBL` and `log2`.

## Integration Points
It is included in `%C%_lsrc` and bridges the public `log2l` API to the double implementation in same-format builds.

## Risks
Behavior for zero, negatives, subnormals, infinities, and NaNs is inherited from `log2`. Wider long-double targets require another implementation.

## Test/Build Signals
Tests should cover powers of two, near-one values, zero, negative values, infinities, NaNs, and comparison with `log2`.
