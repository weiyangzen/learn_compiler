# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_qtos.c

## Purpose

`qp_qtos.c` implements `_Qp_qtos`, converting quad precision to C `float`.

## Important APIs and Data Structures

The exported API is `float _Qp_qtos(const long double *a)`. It declares quad source `A`, single-precision result `R`, and return variable `r`.

## Control Flow

The routine initializes rounding, semi-raw-unpacks the quad input, truncates to single precision with `FP_TRUNC`, packs the result with `FP_PACK_SEMIRAW_S`, and invokes SPARC `fqtos` for exception replay.

## Dependencies

It depends on `soft-fp.h`, `single.h`, `quad.h`, and the soft-fp truncation/packing machinery.

## Integration Points

This is the SPARC helper for quad-to-float conversion and is the narrowest quad floating conversion in this directory.

## Risks

Risks include loss of payload bits in NaNs, overflow and underflow boundaries, sticky-bit rounding, and signed-zero preservation.

## Test and Build Signals

Signals include tests for exact values, values requiring rounding, max/min float boundaries, subnormals, zeros, infinities, NaNs, overflow, underflow, and inexact flags.
