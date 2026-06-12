# Research: sources/newlib-cygwin/newlib/libm/ld128/s_cospil.c

## Purpose
Implements quad-precision `cospil(x)`, computing `cos(pi*x)` accurately for integer, fractional, huge, NaN, and infinity cases.

## Important APIs/data structures
The exported API is `cospil`. Local split constants `pi_hi` and `pi_lo` feed `k_cospil.h` and `k_sinpil.h`. `FFLOORL128` splits large finite arguments into integer and fractional parts.

## Control flow
For `|x| <= 1`, the function uses direct quadrant identities around quarters. For `1 < |x| < 2^112`, it splits integer and fractional parts, computes the fractional cosine/sine branch, and flips sign for odd integer parts. Infinities and NaNs return NaN. Very large integers return `1` or parity-derived `+/-1`.

## Dependencies
Depends on `fpmath.h`, `math.h`, `math_private.h`, `fmodl`, `fabsl`, and the pi kernels.

## Integration points
Used as a public `cos(pi*x)` function and by gamma reflection helpers in neighboring code.

## Risks
Integer/fraction splitting near `2^112` and parity handling are precision-sensitive. Exact quarter cases must return exact zero or signed values where expected.

## Test/build signals
Tests should cover integers, half-integers, quarter offsets, huge integer thresholds `2^112`/`2^113`, NaNs, infinities, and parity flips.
