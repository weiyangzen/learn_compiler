# Research: sources/newlib-cygwin/newlib/libm/common/sqrtl.c

## Purpose
`sqrtl.c` implements the long-double square-root entry point. It forwards to `sqrt` when `long double` equals `double`, otherwise it contains a portable extended-precision Newton refinement based on the platform `ieeefp.h` layout.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `sqrtl`, `inc`, `dec`.
- Includes: <math.h>, "local.h", <float.h>, "ieeefp.h".
- Key preprocessor controls/constants: _LDBL_EQ_DBL, LDBL_NBIT, LDBL_NBIT	0, LDBL_MAX_EXP, LDBL_MAX_EXP	DBL_MAX_EXP, LDBL_MANT_DIG > 100.

## Control Flow
The function handles NaN, infinities, signed zero, and negative inputs first. For real positive long doubles it normalizes subnormals, chooses an exponent split, obtains a double-precision starting estimate, performs Newton-style correction, adjusts exponent bits, and rounds the final value with `inc`/`dec` helpers.

## Dependencies
The file depends on <math.h>, "local.h", <float.h>, "ieeefp.h". Companion calls or helpers observed in the source include sqrt.

## Integration Points
The exported symbol is part of newlib `libm` and is selected by the build for the target precision model. Public callers reach it through `<math.h>`, while internal code relies on fdlibm helper macros for exact IEEE behavior.

## Risks
- Boundary behavior around signed zero, NaN payload propagation, infinities, and subnormal values is the main compatibility risk.

## Test/Build Signals
- Compile under the relevant precision and feature macros, especially `_DOUBLE_IS_32BITS`, `_LDBL_EQ_DBL`, and `__OBSOLETE_MATH` when they appear in the file.
- Exercise normal values plus signed zero, subnormal, infinity, NaN, overflow or underflow thresholds, and rounding-mode-sensitive cases where applicable.
