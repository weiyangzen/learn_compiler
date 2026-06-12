# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_xtoq.c

## Purpose

`qp_xtoq.c` implements `_Qp_xtoq`, converting a signed 64-bit `long` to quad precision on SPARC64.

## Important APIs and Data Structures

The exported API is `void _Qp_xtoq(long double *c, const long a)`. It uses quad temporary `C`, local `long b`, and `FP_FROM_INT_Q(C, b, 64, unsigned long)`.

## Control Flow

The function converts the integer to a normalized quad fraction/exponent pair, raw-packs the quad result to `c`, and declares no exceptions.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and the 64-bit path in `_FP_FROM_INT`.

## Integration Points

This helper supports signed long-to-quad conversion for the SPARC64 quad ABI and complements `_Qp_uxtoq`.

## Risks

Risks include preserving the sign of `LONG_MIN`, handling the full 64-bit magnitude, and avoiding accidental unsigned interpretation of negative values.

## Test and Build Signals

Signals include tests for `0`, `-1`, `LONG_MAX`, `LONG_MIN`, powers of two, exactness, and no raised floating-point exceptions.
