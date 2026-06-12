# Research: sources/newlib-cygwin/newlib/libc/stdlib/gdtoa-gethex.c

## Purpose

`gdtoa-gethex.c` parses C99-style hexadecimal floating literals for gdtoa/strtod conversion. It accepts the mantissa, optional locale decimal point, and binary `p` exponent, then returns a rounded `_Bigint` significand and adjusted exponent.

## Important APIs/Data Structures

- `gethex(struct _reent *ptr, const char **sp, const FPI *fpi, Long *exp, _Bigint **bp, int sign, locale_t loc)` is the parser/rounder entry point.
- `__hexdig` or `__hexdig_fun()` maps bytes to tagged hexadecimal digit values.
- `rshift()` and `increment()` adjust `_Bigint` values during rounding.

## Control Flow

The parser skips the `0x` prefix, consumes leading zeroes, tracks the locale decimal point, scans hexadecimal digits, and parses a `p`/`P` exponent if present. It computes the binary exponent implied by fractional hex digits, packs hex nibbles into a `_Bigint`, normalizes away low zero bits, compares against `FPI` precision and exponent limits, and applies sign-aware rounding. It returns a `STRTOG_*` code while updating `*sp`, `*exp`, and `*bp`.

## Dependencies

`mprec.h` and `gdtoa.h` provide `_Bigint`, `FPI`, `Long`, `STRTOG_*`, and allocation helpers. Locale support is conditional through `__HAVE_LOCALE_INFO__` and `__get_numeric_locale(loc)->decimal_point`.

## Integration Points

This file feeds the hexadecimal-input path used by strtod-family implementations. Its return code must match the gdtoa result taxonomy so callers can distinguish zero, normal, denormal, overflow, underflow, and inexact rounding. The global or functional hex digit table is also shared with `gdtoa-hexnan.c` through `__get_hexdig`.

## Risks

- Locale decimal points longer than one byte are handled by `strncmp`; pointer updates must stay synchronized with `decp_len`.
- Rounding is sensitive to `fpi->nbits`, `emin`, `emax`, and `rounding`, and the negative-sign swap for directed rounding must be correct.
- Very long mantissas can allocate large `_Bigint` objects and exercise overflow paths in exponent arithmetic.
- Small-size builds use `__hexdig_fun()` instead of the lookup table, so both configurations need coverage.

## Test/Build Signals

Tests should include `0x0p0`, fractional forms, missing/invalid `p` exponents, locale decimal separators, denormal boundaries, maximum finite hex literals, overflow literals, directed rounding with positive and negative signs, and `_SMALL_HEXDIG`/size-optimized builds.
