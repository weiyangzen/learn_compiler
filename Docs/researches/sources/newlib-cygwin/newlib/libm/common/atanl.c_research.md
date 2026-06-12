# Research: sources/newlib-cygwin/newlib/libm/common/atanl.c

## Purpose
`atanl.c` implements the same-format long-double wrapper for `atanl`.

## Important APIs/Data Structures
The public API is `long double atanl(long double x)`. Under `_LDBL_EQ_DBL`, it returns `atan(x)`.

## Control Flow
The wrapper contains a single call to the double `atan` function. It is absent on targets with a distinct long-double representation.

## Dependencies
The file includes `<math.h>` and `local.h`; it depends on `_LDBL_EQ_DBL` and `atan`.

## Integration Points
It is compiled from `%C%_lsrc` when long-double support is enabled and no wider format implementation is needed from this file.

## Risks
Precision is limited to double by design on these targets. Special values and signed-zero behavior are delegated to `atan`.

## Test/Build Signals
Tests should compare `atanl` and `atan` across negative, positive, zero, huge, infinite, and NaN inputs on `_LDBL_EQ_DBL` builds.
