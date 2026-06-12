# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_qtox.c

## Purpose

`qp_qtox.c` implements `_Qp_qtox`, converting quad precision to signed 64-bit `long` with truncation toward zero.

## Important APIs and Data Structures

The exported API is `long _Qp_qtox(const long double *a)`. It sets `FP_ROUNDMODE FP_RND_ZERO`, declares quad source `A`, and uses `FP_TO_INT_Q(r, A, 64, 1)`.

## Control Flow

The function raw-unpacks the input, performs software conversion to a 64-bit signed integer, and uses SPARC `fqtox` inside `QP_HANDLE_EXCEPTIONS` to reproduce hardware exception side effects.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and SPARC quad-to-extended-integer assembly.

## Integration Points

`_Qp_qtox` is the signed long conversion helper, paired with `_Qp_qtoux`.

## Risks

Risks include overflow at `LONG_MIN`/`LONG_MAX`, NaN and infinity invalid conversion, negative fractional truncation, and consistency of the temporary unsigned result storage.

## Test and Build Signals

Signals include tests around signed 64-bit limits, fractional truncation, exact powers of two, NaNs, infinities, invalid exceptions, and successful `fqtox` assembly.
