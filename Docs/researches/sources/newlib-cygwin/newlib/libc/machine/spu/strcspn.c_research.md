# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strcspn.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strcspn.c` implements local-storage reject-set scanning by comparing each source vector against all reject bytes and NUL.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strcspn`.
- Direct includes: `spu_intrinsics.h`, `stddef.h`, `vec_literal.h`.

## Control Flow

The scanner loads one source vector, walks the accept/reject set one byte at a time via splats and shuffles, accumulates a vector match mask, and stops when the first nonmatching/matching byte or terminating NUL is identified.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `stddef.h`, `vec_literal.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 96 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
