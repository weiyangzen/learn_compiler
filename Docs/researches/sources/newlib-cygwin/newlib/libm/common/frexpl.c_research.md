# Research: sources/newlib-cygwin/newlib/libm/common/frexpl.c

## Purpose
`frexpl.c` implements `frexpl`, splitting a long-double value into a normalized fraction and an integral exponent.

## Important APIs/Data Structures
The public API is `long double frexpl(long double x, int *eptr)`. For `_LDBL_EQ_DBL`, it delegates to `frexp`. Otherwise it defines a `union ldbl` whose bit fields describe the target long-double format for `LDBL_MANT_DIG` values 53, 64, or 113.

## Control Flow
The function initializes `*eptr` to zero, returns infinities, NaNs, and zero unchanged, scales subnormal values by a power based on mantissa width, extracts the adjusted exponent, then rewrites the exponent field so the returned significand is in the frexp range.

## Dependencies
The file depends on `<math.h>`, `<float.h>`, `local.h`, endian macros such as `__IEEE_LITTLE_ENDIAN` and `__IEEE_BIG_ENDIAN`, and long-double format macros such as `LDBL_MANT_DIG` and `LDBL_MAX_EXP`.

## Integration Points
`frexpl` is listed in the long-double common source list and is used by callers that need exponent decomposition. It is also a dependency pattern for other long-double routines that must understand target representation.

## Risks
The bit-field layout is target-sensitive and contains special cases for mixed word/byte endian targets. Unsupported long-double formats fail at compile time. Strict-aliasing and padding assumptions are concentrated in the union layout.

## Test/Build Signals
Tests should cover normal values, subnormals, zero, infinities, NaNs, and each supported long-double mantissa width. Build signals include target configurations defining the expected endian and long-double macros.
