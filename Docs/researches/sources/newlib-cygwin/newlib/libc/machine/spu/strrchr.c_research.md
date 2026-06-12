# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strrchr.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strrchr.c` implements local-storage last-character search by retaining the most recent matching vector before the terminating NUL.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strrchr`.
- Direct includes: `spu_intrinsics.h`, `stddef.h`, `vec_literal.h`.

## Control Flow

The search walks vectors from the initial string address through the terminating NUL, tracks the latest vector containing the target byte, masks away matches after the terminator, reverses the bit mask, and returns the last matching byte address or NULL.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `stddef.h`, `vec_literal.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 115 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
