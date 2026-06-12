# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_stoq.c

## Purpose

`qp_stoq.c` implements `_Qp_stoq`, converting a C `float` to a pointer-stored quad `long double`.

## Important APIs and Data Structures

The exported API is `void _Qp_stoq(long double *c, const float a)`. It uses `FP_DECL_S(A)` for the source and `FP_DECL_Q(C)` for the destination.

## Control Flow

The function initializes rounding, raw-unpacks the single-precision input, extends it to quad with `FP_EXTEND`, raw-packs the quad result, and supplies a SPARC `fstoq` instruction to `QP_HANDLE_EXCEPTIONS`.

## Dependencies

It depends on `soft-fp.h`, `single.h`, `quad.h`, and the common format-extension logic.

## Integration Points

The helper supports compiler/runtime conversion from `float` to quad `long double` on SPARC.

## Risks

Risks include NaN quiet-bit and payload handling, signed zero preservation, source denormal classification, and incorrect limb count selection.

## Test and Build Signals

Useful signals are successful compile and tests for float normals, subnormals, zeros, infinities, quiet/signaling NaNs, and exact representability in quad.
