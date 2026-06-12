# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strchr.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strchr.c` implements local-storage first-character search with a vector scan that stops at either the target byte or NUL.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strchr`.
- Direct includes: `spu_intrinsics.h`, `stddef.h`.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on direct includes `spu_intrinsics.h`, `stddef.h`; SPU vector intrinsics and 16-byte local-storage load semantics.

## Integration Points

This file integrates with the SPU machine string implementation and overrides/generates libc string behavior for local-storage pointers.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 82 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions.
