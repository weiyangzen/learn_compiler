# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_uxtoq.c

## Purpose

`qp_uxtoq.c` implements `_Qp_uxtoq`, converting an unsigned 64-bit `long` to quad precision.

## Important APIs and Data Structures

The exported API is `void _Qp_uxtoq(long double *c, const unsigned long a)`. It declares quad temporary `C`, local `unsigned long b`, and calls `FP_FROM_INT_Q(C, b, 64, unsigned long)`.

## Control Flow

The unsigned integer is converted into quad exponent and fraction fields, raw-packed to `c`, and completed with `QP_NO_EXCEPTIONS`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and common 64-bit unsigned integer conversion logic.

## Integration Points

The helper supports unsigned long-to-quad conversion on SPARC64 and shares ABI behavior with the other `_Qp_*toq` conversion helpers.

## Risks

Risks include high-bit handling for values above `LONG_MAX`, exponent calculation for `ULONG_MAX`, and raw destination layout assumptions.

## Test and Build Signals

Signals include tests for `0`, `1`, high-bit-only values, `ULONG_MAX`, exactness in quad, and absence of exception flags.
