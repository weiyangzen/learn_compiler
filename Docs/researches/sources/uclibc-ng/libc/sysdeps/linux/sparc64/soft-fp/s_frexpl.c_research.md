# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/s_frexpl.c

## Purpose

`s_frexpl.c` implements `__frexpl` and the weak alias `frexpl` for quad-backed `long double`.

## Important APIs and Data Structures

The exported function is `long double __frexpl(long double arg, int *exp)`. It uses `FP_DECL_EX`, `FP_DECL_Q(A)`, the class field `A_c`, and exponent field `A_e`.

## Control Flow

The function sets `*exp = 0`, unpacks the quad argument canonically, returns the original argument for zero, infinity, and NaN, otherwise writes `*exp = A_e + 1`, sets `A_e = -1`, packs the normalized fraction, and returns it.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and libc alias support for `weak_alias`.

## Integration Points

This file exposes the libm `frexpl` operation using the same quad format and packing semantics as the `_Qp_*` helpers.

## Risks

Risks include mishandling denormal normalization, failing to preserve NaNs/infinities unchanged, incorrect exponent off-by-one behavior, and no explicit `FP_HANDLE_EXCEPTIONS` call after unpacking.

## Test and Build Signals

Signals include tests for normal values where `arg == result * 2^exp`, zeros, infinities, NaNs, denormals, signs, and successful weak alias linkage.
