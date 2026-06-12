# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_flt.c

## Purpose

`qp_flt.c` implements `_Qp_flt`, the boolean quad predicate for `*a < *b`.

## Important APIs and Data Structures

The exported API is `int _Qp_flt(const long double *a, const long double *b)`. It uses `FP_CMP_Q(r, B, A, 3, 2)` and returns whether the interpreted condition code equals the less-than code.

## Control Flow

The function initializes rounding, raw-unpacks operands, computes a comparison, executes a compare instruction in the exception path, reads condition bits, and returns `(r == 1)`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, `FP_CMP_Q`, SPARC compare assembly, and FPU condition-code extraction.

## Integration Points

`_Qp_flt` is one of the ordered boolean comparison helpers used by SPARC quad code generation.

## Risks

Risks include operand reversal, unordered NaN returning true, exception-mode mismatch, and condition-code interpretation errors.

## Test and Build Signals

Signals include tests for less-than true, equal false, greater false, unordered false, signed zeros, infinities, and signaling NaN invalid exceptions.
