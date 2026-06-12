# Research: sources/newlib-cygwin/newlib/libm/common/ldexpl.c

## Purpose
`ldexpl.c` supplies the long-double scale-by-power-of-two API for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double ldexpl(long double value, int exp)`. It delegates to `ldexp(value, exp)`.

## Control Flow
When `_LDBL_EQ_DBL` is defined, the wrapper calls `ldexp` and returns the result. It is inactive for distinct long-double formats.

## Dependencies
The file includes `<math.h>` and `local.h`, and depends on `_LDBL_EQ_DBL` plus `ldexp`.

## Integration Points
`ldexpl` is in `%C%_lsrc` and supports long-double exponent scaling where no separate precision is needed.

## Risks
Overflow, underflow, errno, and rounding behavior are inherited from `ldexp`. Target macro mismatch can cause ABI gaps.

## Test/Build Signals
Tests should cover positive and negative exponents, overflow, underflow, subnormals, zeros, infinities, NaNs, and comparison with `ldexp`.
