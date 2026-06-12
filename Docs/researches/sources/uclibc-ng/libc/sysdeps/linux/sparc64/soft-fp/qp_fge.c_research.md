# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_fge.c

## Purpose

`qp_fge.c` implements `_Qp_fge`, the boolean quad predicate for `*a >= *b`.

## Important APIs and Data Structures

The exported API is `int _Qp_fge(const long double *a`, `const long double *b). It uses raw quad temporaries`, `FP_CMP_Q`, and condition-code-derived integer state.

## Control Flow

The function raw-unpacks operands, computes a soft comparison, executes compare assembly in the exception path, maps the low condition bit with `((_fcw >> 36) & 1)`, and returns `(r <= 0)`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, SPARC condition-code layout, and the common comparison implementation.

## Integration Points

This helper completes the ordered quad relational predicate set used by compiler-emitted SPARC support calls.

## Risks

Risks include unordered NaNs returning true, incorrect interpretation of the low condition bit, and mismatched invalid-exception behavior.

## Test and Build Signals

Signals include successful compile and tests for greater, equal, less, unordered, infinities, signed zeros, and signaling NaN invalid exceptions.
