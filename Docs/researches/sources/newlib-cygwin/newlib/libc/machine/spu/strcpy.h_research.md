# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strcpy.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strcpy.h` provides the inline vectorized `_strncpy` engine shared by SPU `strcpy`, `strncpy`, `strcat`, and `strncat`.

## Important APIs and Data Structures

- Direct includes: `spu_intrinsics.h`, `string.h`, `vec_literal.h`.
- Core data structures are SPU vector types such as `vec_uchar16`, `vec_uint4`, shuffle masks, gather masks, and 16-byte aligned vector pointers.

## Control Flow

The wrapper prepares the destination start point and dispatches to `_strncpy`. `_strncpy` aligns source and destination into 16-byte vector lanes, copies whole vectors until a NUL or length boundary is reached, masks the final partial vector, and optionally pads or appends a terminating NUL for bounded variants.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `string.h`, `vec_literal.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects. The standard non-overlap and destination-capacity preconditions are not defended at runtime.

## Test and Build Signals

Source size signal: 185 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
