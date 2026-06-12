# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_cmpe.c

## Purpose

`qp_cmpe.c` implements `_Qp_cmpe`, a quad comparison helper using the exception-raising SPARC compare behavior.

## Important APIs and Data Structures

The exported API is `int _Qp_cmpe(const long double *a, const long double *b)`. It uses `FP_DECL_EX`, raw quad temporaries, and integer result `r`.

## Control Flow

The function raw-unpacks operands, calls `FP_CMP_Q(r, B, A, 3, 2)`, maps `-1` to `2`, and then passes an `fcmpeq` assembly sequence to `QP_HANDLE_EXCEPTIONS` before reading condition-code bits from the FPU control word.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, `FP_CMP_Q`, `SPARC fcmpeq`, and FPU control-word access.

## Integration Points

The helper is part of the SPARC quad comparison ABI and differs from `_Qp_cmp` mainly in the comparison exception mode supplied to `FP_CMP_Q` and the hardware compare instruction.

## Risks

Risks include wrong exception behavior for quiet versus signaling NaNs, incorrect unordered code handling, and operand-order mistakes hidden by symmetric equal comparisons.

## Test and Build Signals

Useful signals are successful build and tests for ordered less/equal/greater results, unordered NaNs, and invalid-exception behavior for both quiet and signaling NaN inputs.
