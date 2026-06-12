# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_sqrt.c

## Purpose

`qp_sqrt.c` implements `_Qp_sqrt`, computing the quad-precision square root of a pointer-passed `long double`.

## Important APIs and Data Structures

The exported API is `void _Qp_sqrt(long double *c, const long double *a)`. It declares exception state and quad temporaries `A` and `C`.

## Control Flow

The routine initializes rounding, unpacks `a` with `FP_UNPACK_QP`, calls `FP_SQRT_Q(C, A)`, packs the result with `FP_PACK_QP`, and passes an `fsqrtq` inline assembly block to `QP_HANDLE_EXCEPTIONS`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, `and the selected _FP_SQRT_MEAT_Q` implementation from the limb headers.

## Integration Points

`_Qp_sqrt` is the runtime helper for SPARC quad square root and uses the same quad packing and exception path as the arithmetic helpers.

## Risks

Risks include invalid exceptions for negative nonzero inputs, signed-zero preservation, NaN quieting, rounding of irrational roots, and consistency between software and hardware exception generation.

## Test and Build Signals

Signals include object build success and tests for exact square roots, non-square finite values, `+0`, `-0`, negative inputs, infinity, NaNs, denormals, and inexact/invalid flags.
