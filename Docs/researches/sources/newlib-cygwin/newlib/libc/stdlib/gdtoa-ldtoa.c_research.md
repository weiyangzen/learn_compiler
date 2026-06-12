# Research: sources/newlib-cygwin/newlib/libc/stdlib/gdtoa-ldtoa.c

## Purpose

`gdtoa-ldtoa.c` adapts gdtoa's generic conversion engine to newlib's `_ldtoa_r` long-double API and provides `_ldcheck()` classification for long double values.

## Important APIs/Data Structures

- `_ldtoa_r(struct _reent *ptr, long double ld, int mode, int ndigits, int *decpt, int *sign, char **rve)` returns a dtoa-style digit string for a long double.
- `_ldcheck(long double *d)` returns `0` for ordinary values, `1` for NaN, and `2` for infinity.
- `FPI`, `struct ieee_ext`, `EXT_TO_ARRAY32`, `LDBL_*`, and `STRTOG_*` define the long-double conversion contract.

## Control Flow

When `long double` has more precision than `double`, `_ldtoa_r()` builds an `FPI` from `LDBL_MANT_DIG`, exponent limits, and `FLT_ROUNDS`, extracts sign/exponent/significand fields from `struct ieee_ext`, classifies the value with `fpclassify()`, and calls `gdtoa()`. If `long double` is equivalent to `double`, it delegates to `_dtoa_r()`. Special gdtoa decimal-point sentinels are translated to `INT_MAX` for this API.

## Dependencies

`machine/ieee.h` supplies long-double layout macros, `math.h` supplies `fpclassify`, and `gdtoaimp.h` supplies gdtoa and dtoa result management. `_REENT_CHECK_MP` and `_REENT_MP_RESULT` attach allocation to the reentrancy object.

## Integration Points

The file is the bridge from libc long-double formatting to the gdtoa core. `DEF_STRONG(_ldtoa_r)` exposes the symbol for libc users, while `_ldcheck()` supports callers that need to identify NaN and infinity before formatting.

## Risks

- The cast to `struct ieee_ext *` assumes the target's long-double layout matches `machine/ieee.h`.
- Directed rounding is adjusted based on sign; mistakes invert upward/downward rounding for negative values.
- Targets where `LDBL_MANT_DIG == DBL_MANT_DIG` bypass gdtoa and depend on `_dtoa_r` behavior.

## Test/Build Signals

Builds should cover both extended-precision and double-equivalent long-double targets. Runtime checks need normal, subnormal, zero, infinity, NaN, negative values under directed rounding, and a value whose decimal exponent would collide with the historical `9999` sentinel.
