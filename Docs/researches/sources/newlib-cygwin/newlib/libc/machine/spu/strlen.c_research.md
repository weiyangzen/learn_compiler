# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strlen.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strlen.c` implements local-storage string length with 16-byte SPU vector loads and NUL-byte gathers.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strlen`.
- Direct includes: `spu_intrinsics.h`, `stddef.h`.

## Control Flow

The routine masks off bytes before the original unaligned pointer, gathers byte-wise comparisons against zero, counts leading nonmatching bits, and advances one 16-byte vector at a time until the terminating NUL is found.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `stddef.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 68 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
