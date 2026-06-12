# Research: sources/newlib-cygwin/newlib/libc/machine/spu/straddr.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/straddr.h` provides the inline vectorized `_straddr` helper that finds the terminating NUL byte in a local-storage string.

## Important APIs and Data Structures

- Direct includes: `spu_intrinsics.h`, `vec_literal.h`.
- Core data structures are SPU vector types such as `vec_uchar16`, `vec_uint4`, shuffle masks, gather masks, and 16-byte aligned vector pointers.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `vec_literal.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 75 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
