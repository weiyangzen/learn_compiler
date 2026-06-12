# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_sub.c

## Purpose

`qp_sub.c` implements `_Qp_sub`, the SPARC quad helper for `*c = *a - *b`.

## Important APIs and Data Structures

The exported API is `void _Qp_sub(long double *c`, `const long double *a`, `const long double *b). The soft-fp state is FP_DECL_EX plus quad temporaries declared by FP_DECL_Q(A)`, `FP_DECL_Q(B)`, `and FP_DECL_Q(C)`.

## Control Flow

The function initializes rounding, unpacks both pointer operands with `FP_UNPACK_SEMIRAW_QP`, computes `FP_SUB_Q(C, A, B)`, packs through `FP_PACK_SEMIRAW_QP`, and uses a SPARC `fsubq` inline assembly block for exception handling.

## Dependencies

It depends on `soft-fp.h` and `quad.h`, especially the semi-raw quad pack/unpack and subtraction macros.

## Integration Points

The symbol is used by SPARC code generation or runtime libraries that need quad subtraction. It shares the same packing, rounding, and exception model as `_Qp_add`.

## Risks

Subtraction is sensitive to cancellation, signed zero selection, operand order, and sticky bits during alignment. Inline assembly exception behavior must match the software path.

## Test and Build Signals

Signals include compiling the SPARC inline assembly, exporting `_Qp_sub`, and tests for cancellation, opposite signs, signed zero, infinities, NaNs, denormals, overflow, underflow, and inexact results.
