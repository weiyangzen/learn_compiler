# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_fle.c

## Purpose

`qp_fle.c` implements `_Qp_fle`, the boolean quad predicate for `*a <= *b`.

## Important APIs and Data Structures

The exported API is `int _Qp_fle(const long double *a, const long double *b)`. It uses raw quad temporaries and `FP_CMP_Q(r, B, A, -2, 2)`.

## Control Flow

The routine raw-unpacks operands, computes a soft comparison, executes a SPARC compare in the exception path, maps the condition bits with `((_fcw >> 36) & 2) ? -1 : 0`, and returns whether the result is nonnegative.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, SPARC condition-code layout, and the shared comparison macros.

## Integration Points

The helper is paired with `_Qp_flt`, `_Qp_fgt`, `and _Qp_fge` to implement ordered relational operators for quad values.

## Risks

Risks include unordered values passing as true, subtle condition-bit mapping errors, and invalid-exception behavior differing from the SPARC hardware compare.

## Test and Build Signals

Build and runtime signals should cover less, equal, greater, unordered, infinities, signed zeros, and signaling NaN exception behavior.
