# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_uitoq.c

## Purpose

`qp_uitoq.c` implements `_Qp_uitoq`, converting an unsigned 32-bit integer to quad precision.

## Important APIs and Data Structures

The exported API is `void _Qp_uitoq(long double *c, const unsigned int a)`. It declares quad temporary `C` and uses `FP_FROM_INT_Q(C, b, 32, unsigned int)`.

## Control Flow

The input is copied to local `b`, converted to quad with the soft-fp integer conversion macro, raw-packed to the destination pointer, and marked as no-exception work with `QP_NO_EXCEPTIONS`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and common integer-to-floating conversion macros.

## Integration Points

The helper is used by SPARC runtime code for unsigned int-to-quad conversions and mirrors `_Qp_itoq` with unsigned source semantics.

## Risks

Risks include treating the high bit as signed, incorrect exponent selection for `UINT_MAX`, and raw pack layout errors.

## Test and Build Signals

Signals include tests for `0`, `1`, powers of two, `UINT_MAX`, exactness of all sampled 32-bit values, and absence of exceptions.
