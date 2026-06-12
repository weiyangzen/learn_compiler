# Research: sources/newlib-cygwin/newlib/libm/common/atanhl.c

## Purpose
`atanhl.c` supplies the inverse hyperbolic tangent long-double symbol on double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double atanhl(long double x)`. It delegates to `atanh` when `_LDBL_EQ_DBL` is enabled.

## Control Flow
The function directly returns `atanh(x)`. No code is emitted when `long double` is distinct from `double`.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `atanh`.

## Integration Points
The file is in the common long-double source list and fills the public `atanhl` API for same-format targets.

## Risks
Pole behavior at `+-1`, domain errors outside `[-1, 1]`, errno, and exceptions are inherited from `atanh`. A wrong guard can hide a needed true long-double implementation.

## Test/Build Signals
Tests should cover values near `+-1`, zeros, out-of-domain inputs, infinities, NaNs, and parity with `atanh`.
