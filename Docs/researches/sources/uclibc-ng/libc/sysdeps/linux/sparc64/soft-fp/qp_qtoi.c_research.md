# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_qtoi.c

## Purpose

`qp_qtoi.c` implements `_Qp_qtoi`, converting quad precision to signed 32-bit `int` using round-toward-zero semantics.

## Important APIs and Data Structures

The exported API is `int _Qp_qtoi(const long double *a)`. The file defines `FP_ROUNDMODE FP_RND_ZERO`, declares quad source `A`, and uses an unsigned local result container for `FP_TO_INT_Q`.

## Control Flow

The function raw-unpacks the quad operand, converts to a 32-bit signed integer with `FP_TO_INT_Q(r, A, 32, 1)`, then uses SPARC `fqtoi` in `QP_HANDLE_EXCEPTIONS` to mirror hardware exception behavior before returning `r`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, `FP_TO_INT_Q`, and SPARC integer conversion assembly.

## Integration Points

`_Qp_qtoi` is the signed int result counterpart to `_Qp_qtoui`, `_Qp_qtox`, and `_Qp_qtoux`.

## Risks

Risks include overflow invalid exceptions, NaN conversion behavior, negative-to-unsigned temporary representation, and truncation of fractional values.

## Test and Build Signals

Signals include tests for positive and negative fractions, boundary values around `INT_MIN` and `INT_MAX`, NaNs, infinities, invalid exceptions, and exact integer inputs.
