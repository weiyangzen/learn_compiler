# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/op-2.h

## Purpose

`op-2.h` implements the two-word fraction backend. On 64-bit SPARC quad precision uses this path because the 113-bit IEEE quad significand plus soft-fp work bits fits into two 64-bit words.

## Important APIs and Data Structures

`_FP_FRAC_DECL_2(X)` declares `X_f0` and `X_f1`. The file defines two-word copy, set, shifting, sticky shifting, add/subtract, comparison, zero/negative/overflow predicates, raw pack/unpack, wide multiplication variants, division via `udiv`, square root, assemble/disassemble, and copy macros between one- and two-word fractions.

## Control Flow

Macros operate on low word `f0` and high word `f1`, propagating carries and borrows explicitly. Multiplication paths build double-width products and normalize them with sticky shifts. Division and square root iterate over normalized limbs and use helper quotient estimates.

## Dependencies

The header depends on `_FP_W_TYPE sizing`, `longlong.h arithmetic primitives`, `format unions such as _FP_UNION_Q`, and common soft-fp constants for work bits, overflow masks, and high bits.

## Integration Points

`quad.h maps FP_DECL_Q`, `FP_ADD_Q`, `FP_MUL_Q`, `FP_DIV_Q`, `FP_SQRT_Q`, `FP_TO_INT_Q`, `and FP_FROM_INT_Q to two-word implementations on SPARC64. Most _Qp_*` C entry points therefore exercise this header.

## Risks

The riskiest areas are carry propagation across `f0`/`f1`, sticky-bit generation during cross-word shifts, quotient estimation in division, and endianness-sensitive raw pack/unpack.

## Test and Build Signals

Signals include successful SPARC64 builds, quad add/subtract/multiply/divide/sqrt tests around powers of two, denormal boundaries, carry boundaries between limbs, and conversion tests that assemble or disassemble 32-bit and 64-bit integers.
