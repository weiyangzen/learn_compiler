# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_fgt.c

## Purpose

`qp_fgt.c` implements `_Qp_fgt`, the boolean quad predicate for `*a > *b`.

## Important APIs and Data Structures

The exported API is `int _Qp_fgt(const long double *a`, `const long double *b). It uses FP_DECL_Q temporaries`, `FP_CMP_Q`, and integer condition-code interpretation.

## Control Flow

The routine raw-unpacks both operands, computes `FP_CMP_Q(r, B, A, 3, 2)`, then in the exception path executes a compare, reads condition bits, subtracts `3`, and returns true when `r == -1`.

## Dependencies

Dependencies are `soft-fp.h`, `quad.h`, SPARC compare assembly, and FPU control-word condition bits.

## Integration Points

`_Qp_fgt` is a relational predicate helper for quad `long double` operations in SPARC runtime support.

## Risks

Risks include reversed greater/less mappings, unordered NaN behavior, and quiet/signaling NaN exception differences.

## Test and Build Signals

Signals include tests for greater-than true, less/equal false, unordered false, infinities, signed zeros, and invalid exception behavior for signaling NaNs.
