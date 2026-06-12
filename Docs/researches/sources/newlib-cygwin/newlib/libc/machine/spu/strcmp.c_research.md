# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strcmp.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strcmp.c` implements local-storage lexicographic string comparison with vector alignment and byte-lane masks.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strcmp`.
- Direct includes: `spu_intrinsics.h`, `vec_literal.h`.

## Control Flow

The comparison path shuffles both potentially unaligned strings into aligned 16-byte vectors, repeats until a difference, NUL, or count limit appears, then uses gathered greater-than/less-than masks to return the first byte's ordering.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `vec_literal.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 94 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
