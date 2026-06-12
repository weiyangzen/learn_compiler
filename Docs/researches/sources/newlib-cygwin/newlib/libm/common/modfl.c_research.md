# Research: sources/newlib-cygwin/newlib/libm/common/modfl.c

## Purpose
`modfl.c` supplies the long-double fractional/integer split function for targets where `long double` equals `double`.

## Important APIs/Data Structures
The public API is `long double modfl(long double x, long double *iptr)`. It delegates to `modf(x, (double *)iptr)` under `_LDBL_EQ_DBL`.

## Control Flow
The wrapper calls `modf`, storing the integer part through the caller-provided pointer and returning the fractional part. No implementation is emitted for wider long-double targets.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `modf`.

## Integration Points
It is listed in `%C%_lsrc` and provides the public `modfl` API for same-format ABI targets.

## Risks
The cast from `long double *` to `double *` is valid only when the types are representation-compatible under `_LDBL_EQ_DBL`. Pointer aliasing and object-size assumptions make the guard especially important.

## Test/Build Signals
Tests should verify both returned fractional part and stored integer part for positive/negative values, signed zeros, infinities, NaNs, and parity with `modf`.
