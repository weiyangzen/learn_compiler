# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_div.c

## Purpose

`qp_div.c` implements `_Qp_div`, the quad-precision division helper for `*c = *a / *b`.

## Important APIs and Data Structures

The exported API is `void _Qp_div(long double *c`, `const long double *a`, `const long double *b). It uses FP_DECL_EX and quad temporaries A`, `B`, `and C`.

## Control Flow

The function initializes rounding, fully unpacks both pointer operands, evaluates `FP_DIV_Q(C, A, B)`, packs the result with `FP_PACK_QP`, and supplies a SPARC `fdivq` sequence to `QP_HANDLE_EXCEPTIONS`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and the limb division backend selected through the quad macros.

## Integration Points

`_Qp_div` is the SPARC runtime/compiler helper for quad division and shares exception behavior with the common soft-fp division logic.

## Risks

Division risks include divide-by-zero handling, invalid `0/0` and `inf/inf`, quotient-estimation edge cases, rounding of repeating results, and correct exception replay.

## Test and Build Signals

Good signals are successful assembly constraints, the `_Qp_div` symbol in the built library, and tests for finite division, divide-by-zero, invalid divisions, NaNs, infinities, denormals, overflow, underflow, and inexact.
