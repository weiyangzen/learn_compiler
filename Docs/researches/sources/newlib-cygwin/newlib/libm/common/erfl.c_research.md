# Research: sources/newlib-cygwin/newlib/libm/common/erfl.c

## Purpose
`erfl.c` provides the long-double error function API on same-format long-double targets.

## Important APIs/Data Structures
The public API is `long double erfl(long double x)`. Under `_LDBL_EQ_DBL`, it delegates to `erf`.

## Control Flow
The wrapper returns `erf(x)` and has no additional branches. It is not compiled into an implementation when long double is distinct from double.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `erf`.

## Integration Points
It is in the common long-double source list and supplies `erfl` where double precision is the ABI's long-double precision.

## Risks
All approximation behavior is inherited from `erf`. Missing alternate implementations on wider targets would leave the symbol unresolved.

## Test/Build Signals
Tests should cover symmetry, zero, moderate values, saturation near `+-1`, infinities, NaNs, and comparison with `erf`.
