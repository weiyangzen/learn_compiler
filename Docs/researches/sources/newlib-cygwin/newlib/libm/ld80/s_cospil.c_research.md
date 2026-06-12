# Research: sources/newlib-cygwin/newlib/libm/ld80/s_cospil.c

## Purpose
Implements 80-bit `cospil(x)`, computing `cos(pi*x)` with exact integer and quadrant behavior.

## Important APIs/data structures
The exported API is `cospil`. It uses `EXTRACT_LDBL80_WORDS` and `INSERT_LDBL80_WORDS` to inspect and truncate integer parts, plus split `pi_hi`/`pi_lo` for kernels.

## Control flow
The function takes the absolute value through word manipulation, handles `|x| < 1` by quarter-based identities, handles `1 <= |x| < 2^63` by truncating the integer part and evaluating the fractional part, flips sign for odd integer parity, returns NaN for NaN/Inf, and returns `1` for huge finite integers.

## Dependencies
Depends on `stdint.h`, `fpmath.h`, `math.h`, `math_private.h`, optional i386 `<ieeefp.h>`, and pi kernels.

## Integration points
Used as a public pi-scaled cosine and by `tgammal` reflection.

## Risks
Integer truncation and parity extraction are hand-coded for ld80 representation. The code subtracts large constants before casting to avoid integer conversion range issues.

## Test/build signals
Tests should cover integers, odd/even parity, half-integers, quarter offsets, huge values above `2^63`, NaN/Inf, and i386 builds.
