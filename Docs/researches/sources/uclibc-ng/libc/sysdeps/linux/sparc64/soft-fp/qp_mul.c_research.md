# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_mul.c

## Purpose

`qp_mul.c` implements `_Qp_mul`, multiplying two quad-precision operands and storing the quad result.

## Important APIs and Data Structures

The exported API is `void _Qp_mul(long double *c, const long double *a, const long double *b)`. It defines `_FP_MUL_MEAT_RESET_FE` as a no-op before including `soft-fp.h`, then uses `FP_DECL_EX` and `FP_DECL_Q` temporaries.

## Control Flow

The routine initializes rounding, fully unpacks both operands with `FP_UNPACK_QP`, calls `FP_MUL_Q`, packs with `FP_PACK_QP`, and invokes `QP_HANDLE_EXCEPTIONS` with a block that restores the FPU control word and executes `fmulq`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and the two- or four-limb multiplication meat selected by the quad configuration.

## Integration Points

The `_Qp_mul` symbol is the SPARC quad multiplication runtime hook. The no-op reset macro coordinates with `QP_HANDLE_EXCEPTIONS`, which reloads FPU state anyway.

## Risks

Risks include product normalization errors, double-rounding-like mistakes in sticky bits, overflow/underflow classification, and divergence between software multiplication and hardware exception simulation.

## Test and Build Signals

Signals include clean compilation, `_Qp_mul` symbol availability, and tests for exact products, halfway rounding, multiplication by zero/infinity/NaN, subnormal inputs, overflow, underflow, and inexact flags.
