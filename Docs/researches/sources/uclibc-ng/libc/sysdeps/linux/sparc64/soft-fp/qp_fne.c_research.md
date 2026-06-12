# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_fne.c

## Purpose

`qp_fne.c` implements `_Qp_fne`, returning whether two quad operands are not equal.

## Important APIs and Data Structures

The exported API is `int _Qp_fne(const long double *a, const long double *b)`. It uses raw quad temporaries and `FP_CMP_EQ_Q` before converting the condition result to a boolean.

## Control Flow

The function raw-unpacks both operands, performs the soft equality comparison, then uses `fcmpq` in `QP_HANDLE_EXCEPTIONS` and reads the FPU condition bits. It returns true when the resulting comparison code is nonzero.

## Dependencies

Dependencies are `soft-fp.h`, `quad.h`, `FP_CMP_EQ_Q`, SPARC compare assembly, and the FPU control-word access path.

## Integration Points

This predicate is part of the quad boolean comparison helper set used by generated SPARC code for `long double` comparisons.

## Risks

The key semantic risk is NaN handling: unordered comparisons should produce not-equal while still raising invalid for signaling NaNs according to the selected compare mode.

## Test and Build Signals

Signals include successful compile and tests for equal values, unequal values, signed zero equality, unordered NaNs, and exception flags on signaling NaN input.
