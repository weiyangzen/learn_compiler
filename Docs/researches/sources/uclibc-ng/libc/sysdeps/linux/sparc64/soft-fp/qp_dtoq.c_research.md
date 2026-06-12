# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_dtoq.c

## Purpose

`qp_dtoq.c` implements `_Qp_dtoq`, converting a C `double` to a pointer-stored quad `long double`.

## Important APIs and Data Structures

The exported API is `void _Qp_dtoq(long double *c, const double a)`. It declares a double temporary with `FP_DECL_D(A)` and a quad temporary with `FP_DECL_Q(C)`.

## Control Flow

The function initializes rounding, raw-unpacks the double operand, extends it to quad with `FP_EXTEND` using limb counts selected by `_FP_W_TYPE_SIZE`, raw-packs the quad result to `c`, and uses SPARC `fdtoq` in the exception handler path.

## Dependencies

It depends on `soft-fp.h`, `double.h`, `quad.h`, and cross-format extension macros from the soft-fp framework.

## Integration Points

`_Qp_dtoq` is the SPARC runtime helper for double-to-quad conversion and shares raw quad packing with integer-to-quad helpers.

## Risks

Risks include incorrect NaN payload extension, signed zero preservation, denormal handling, and compile-time limb-count branch mismatches.

## Test and Build Signals

Signals include tests for finite exact conversions, double denormals, infinities, NaNs, signed zeros, and successful assembly of the `fdtoq` path.
