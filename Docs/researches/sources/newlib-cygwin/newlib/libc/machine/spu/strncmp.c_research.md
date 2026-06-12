# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strncmp.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strncmp.c` implements bounded local-storage string comparison using `_strncmp_internal` with NUL detection enabled.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strncmp`.
- Direct includes: `spu_intrinsics.h`, `stddef.h`, `strncmp.h`.
- Core data structures are SPU vector types such as `vec_uchar16`, `vec_uint4`, shuffle masks, gather masks, and 16-byte aligned vector pointers.

## Control Flow

The comparison path shuffles both potentially unaligned strings into aligned 16-byte vectors, repeats until a difference, NUL, or count limit appears, then uses gathered greater-than/less-than masks to return the first byte's ordering.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `stddef.h`, `strncmp.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 46 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
