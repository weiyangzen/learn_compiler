# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_add.c

## Purpose

`qp_add.c` implements the SPARC quad-precision ABI helper `_Qp_add`, computing `*c = *a + *b` for pointer-passed `long double` values.

## Important APIs and Data Structures

The exported API is `void _Qp_add(long double *c`, `const long double *a`, `const long double *b). It declares soft-fp exception state with FP_DECL_EX and quad temporaries A`, `B`, `and C with FP_DECL_Q`.

## Control Flow

The routine initializes rounding mode, unpacks both operands in semi-raw quad form, calls `FP_ADD_Q(C, A, B)`, packs the semi-raw result to `c`, and then passes a SPARC `faddq` inline assembly sequence to `QP_HANDLE_EXCEPTIONS`.

## Dependencies

It depends on `soft-fp.h` for rounding and exception macros and on `quad.h` for quad declarations, unpacking, addition, and packing.

## Integration Points

This is a compiler/runtime helper for quad addition on SPARC. It integrates with callers expecting the `_Qp_add` symbol and with the shared quad arithmetic semantics in `op-common.h`.

## Risks

Risks include semi-raw NaN and denormal handling, rounding-mode drift, pointer alignment for 16-byte operands, and mismatches between the software result and the exception-simulation assembly.

## Test and Build Signals

Useful signals are successful object compilation, ABI symbol presence for `_Qp_add`, and runtime tests for normal sums, cancellation, signed zeros, infinities, NaNs, overflow, underflow, and inexact exceptions.
