# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/s_scalbnl.c

## Purpose

`s_scalbnl.c` implements `__scalbnl`, scaling a `long double` by a power of two using direct exponent adjustment.

## Important APIs and Data Structures

The exported function is `long double __scalbnl(long double arg, int exp)`. It declares quad temporary `A`, reads class `A_c`, adjusts exponent `A_e`, and packs into local `r`.

## Control Flow

The routine unpacks `arg`, returns zero directly, returns NaN or infinity after `FP_HANDLE_EXCEPTIONS`, adds `exp` to the unbiased exponent for normal values, packs the adjusted quad result, handles exceptions, and returns it.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and common canonical unpack/pack behavior.

## Integration Points

This is the quad-backed `scalbnl` implementation used by libc/libm on SPARC64 and mirrors `__scalblnl`.

## Risks

Risks include overflow and underflow exception correctness, denormal creation, preserving special values, and integer exponent range assumptions.

## Test and Build Signals

Signals include tests for exact powers-of-two scaling, large positive and negative exponents, zeros, infinities, NaNs, denormal boundaries, and floating-point exception flags.
