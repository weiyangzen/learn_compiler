# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_cmp.c

## Purpose

`qp_cmp.c` implements `_Qp_cmp`, returning the SPARC floating condition-code style comparison result for two quad operands.

## Important APIs and Data Structures

The exported API is `int _Qp_cmp(const long double *a, const long double *b)`. It declares raw quad temporaries `A` and `B` and an integer result `r`.

## Control Flow

The routine initializes rounding, raw-unpacks both operands, calls `FP_CMP_Q(r, B, A, 3, 1)`, maps `-1` to condition code `2`, and then uses `fcmpq` plus `_FPU_GETCW` in the exception handler path to read hardware condition code bits.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, `FP_CMP_Q`, SPARC quad compare assembly, and FPU control-word access macros visible through the include stack.

## Integration Points

The result feeds callers that expect SPARC condition code encoding rather than a C boolean. It is related to `_Qp_cmpe`, which uses the exception-raising compare variant.

## Risks

Risks include reversed operand ordering, incorrect mapping of less-than to condition bits, unordered NaN handling, and missing invalid exceptions for signaling NaNs.

## Test and Build Signals

Signals include building the inline `fcmpq` path and tests that verify equal, less, greater, unordered, quiet NaN, and signaling NaN cases against expected SPARC condition-code values.
