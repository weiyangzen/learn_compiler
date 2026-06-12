# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_feq.c

## Purpose

`qp_feq.c` implements `_Qp_feq`, returning whether two quad operands compare equal.

## Important APIs and Data Structures

The exported API is `int _Qp_feq(const long double *a, const long double *b)`. It uses raw quad temporaries and the `FP_CMP_EQ_Q` comparison macro.

## Control Flow

The routine initializes rounding, raw-unpacks operands, computes equality with `FP_CMP_EQ_Q(r, A, B, 1)`, optionally executes `fcmpq` through `QP_HANDLE_EXCEPTIONS`, reads the condition code, and returns `!r`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, SPARC quad compare assembly, and FPU control-word reading in the exception path.

## Integration Points

`_Qp_feq is a boolean predicate wrapper over the quad comparison machinery and complements _Qp_fne`, `_Qp_flt`, `_Qp_fle`, `_Qp_fgt`, `and _Qp_fge`.

## Risks

Risks include unordered NaNs being mistaken for equality, signed zero mishandling, and mismatch between software `FP_CMP_EQ_Q` and condition-code interpretation.

## Test and Build Signals

Signals include tests for equal finite values, unequal finite values, `+0 == -0`, infinities, quiet NaNs, signaling NaNs, and invalid exception behavior.
