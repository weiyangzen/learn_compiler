# Research: sources/newlib-cygwin/newlib/libc/include/ieeefp.h

## Purpose
This header exposes legacy IEEE floating-point shape types, rounding and exception control APIs, and constants used by libm and tests.

## Important APIs/data structures
It defines endian-dependent `__ieee_double_shape_type` and `__ieee_float_shape_type` unions, extended precision layout types when long double differs from double, rounding types `fp_rnd`, exception type `fp_except`, integer rounding type `fp_rdi`, and functions such as `fpgetround`, `fpsetround`, `fpgetmask`, `fpsetmask`, `fpgetsticky`, `fpsetsticky`, `fpgetroundtoi`, and `fpsetroundtoi`.

## Control flow
There is no header runtime flow. Preprocessor branches select layouts based on `__IEEE_BIG_ENDIAN`, `__IEEE_LITTLE_ENDIAN`, `__SMALL_BITFIELDS`, `_LDBL_EQ_DBL`, `LDBL_MANT_DIG`, and `_DOUBLE_IS_32BITS`.

## Dependencies
It includes `_ansi.h`, `machine/ieeefp.h`, and `float.h`.

## Integration points
Libm internals and tests can use the shape unions to inspect floating-point bits and the declared functions to manipulate FP state.

## Risks
Bitfield layout is compiler- and ABI-sensitive. The header emits preprocessor errors for unsupported long-double mantissa sizes or inconsistent double/long-double configuration.

## Test/build signals
Builds across endian and floating-point ABI variants are important. Tests should verify shape union field interpretations, rounding APIs, and exception mask/sticky behavior.
