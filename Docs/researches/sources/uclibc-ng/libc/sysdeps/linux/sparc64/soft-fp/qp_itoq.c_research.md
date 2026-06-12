# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_itoq.c

## Purpose

`qp_itoq.c` implements `_Qp_itoq`, converting a signed 32-bit `int` to quad precision.

## Important APIs and Data Structures

The exported API is `void _Qp_itoq(long double *c, const int a)`. It declares quad temporary `C`, copies `a` into local `int b`, and calls `FP_FROM_INT_Q(C, b, 32, unsigned int)`.

## Control Flow

The function builds the quad representation from the integer, raw-packs it to `c`, and ends with `QP_NO_EXCEPTIONS` because all 32-bit integers are exactly representable in quad.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and `_FP_FROM_INT` logic from `op-common.h`.

## Integration Points

This is the SPARC ABI helper for signed int-to-quad conversion, parallel to `_Qp_uitoq`, `_Qp_xtoq`, and `_Qp_uxtoq`.

## Risks

Risks include signedness handling through the `rtype` macro argument, sign extension of the local copy, and raw packing layout errors.

## Test and Build Signals

Signals include tests for `0`, `1`, `-1`, `INT_MAX`, `INT_MIN`, and absence of floating-point exception flags.
