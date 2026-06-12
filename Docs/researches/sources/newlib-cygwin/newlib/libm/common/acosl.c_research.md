# Research: sources/newlib-cygwin/newlib/libm/common/acosl.c

## Purpose
`acosl.c` provides the `acosl` long-double symbol when `long double` is ABI-equivalent to `double`.

## Important APIs/Data Structures
The public API is `long double acosl(long double x)`. Under `_LDBL_EQ_DBL`, it delegates to `acos`.

## Control Flow
When compiled, the function passes `x` to `acos` and returns the converted result. When `_LDBL_EQ_DBL` is absent, no function body is emitted from this file.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and the double-precision `acos` implementation.

## Integration Points
`acosl` is part of `%C%_lsrc` and fills in long-double APIs for targets without a wider long-double format.

## Risks
Behavior, precision, errno, and floating-point exceptions are inherited from `acos`. Incorrect macro configuration can cause duplicate or missing `acosl` symbols.

## Test/Build Signals
Tests should cover values in `[-1, 1]`, boundary points, infinities, NaNs, and domain errors. Build signals include symbol presence only on `_LDBL_EQ_DBL` configurations.
