# Research: sources/newlib-cygwin/newlib/libm/common/acoshl.c

## Purpose
`acoshl.c` provides the `acoshl` long-double symbol on targets where `long double` has the same representation and precision as `double`.

## Important APIs/Data Structures
The public API is `long double acoshl(long double x)`. Under `_LDBL_EQ_DBL`, it delegates directly to the double-precision `acosh` function. No private data structures are defined.

## Control Flow
The only runtime path is compiled when `_LDBL_EQ_DBL` is defined: receive `x`, call `acosh(x)`, and return the result as `long double`. When the macro is not defined, this file emits no implementation.

## Dependencies
The file includes `<math.h>` and `local.h`. It depends on `_LDBL_EQ_DBL` and the availability of `acosh`.

## Integration Points
It is listed in the long-double source list in `common/Makefile.inc` and supplies the public `acoshl` symbol for double-equivalent long-double ABIs. Other targets are expected to supply a true long-double implementation elsewhere.

## Risks
The guard must match the target ABI; otherwise the symbol may be missing or incorrectly use double precision. Domain and errno behavior are inherited from `acosh`.

## Test/Build Signals
Builds with `_LDBL_EQ_DBL` should export `acoshl`. Tests should compare `acoshl` to `acosh` for normal values, boundary value `1`, infinities, NaNs, and domain errors below `1`.
