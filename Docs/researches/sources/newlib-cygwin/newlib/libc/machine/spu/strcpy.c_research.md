# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strcpy.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strcpy.c` implements local-storage string copy by dispatching to the shared vector `_strncpy` engine without a length limit.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strcpy`.
- Direct includes: `stddef.h`, `strcpy.h`.
- Core data structures are SPU vector types such as `vec_uchar16`, `vec_uint4`, shuffle masks, gather masks, and 16-byte aligned vector pointers.

## Control Flow

The wrapper prepares the destination start point and dispatches to `_strncpy`. `_strncpy` aligns source and destination into 16-byte vector lanes, copies whole vectors until a NUL or length boundary is reached, masks the final partial vector, and optionally pads or appends a terminating NUL for bounded variants.

## Dependencies

The file depends on direct includes `stddef.h`, `strcpy.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects. The standard non-overlap and destination-capacity preconditions are not defended at runtime.

## Test and Build Signals

Source size signal: 41 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
