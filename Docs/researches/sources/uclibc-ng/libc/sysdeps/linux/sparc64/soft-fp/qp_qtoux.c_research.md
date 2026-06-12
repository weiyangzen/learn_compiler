# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_qtoux.c

## Purpose

`qp_qtoux.c` implements `_Qp_qtoux`, converting quad precision to unsigned 64-bit `long` with truncation toward zero.

## Important APIs and Data Structures

The exported API is `unsigned long _Qp_qtoux(const long double *a)`. It sets `FP_ROUNDMODE FP_RND_ZERO`, declares quad source `A`, and uses `FP_TO_INT_Q(r, A, 64, -1)` for unsigned conversion.

## Control Flow

The routine raw-unpacks the quad input, converts to unsigned 64-bit integer in software, and then executes `fqtox` inside `QP_HANDLE_EXCEPTIONS` to mirror hardware exception effects before returning `r`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and SPARC quad-to-64-bit conversion assembly.

## Integration Points

This helper supports unsigned long conversions from quad and complements `_Qp_qtox`.

## Risks

Risks include negative input behavior, values above `ULONG_MAX`, NaN/infinity invalid exceptions, and hardware replay limitations for unsigned conversions.

## Test and Build Signals

Signals include tests for zero, fractional inputs, high-bit values, `ULONG_MAX` boundaries, negative inputs, NaNs, infinities, and invalid exception flags.
