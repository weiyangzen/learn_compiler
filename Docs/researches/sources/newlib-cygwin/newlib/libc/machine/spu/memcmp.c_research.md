# Research: sources/newlib-cygwin/newlib/libc/machine/spu/memcmp.c

## Purpose
Implements the SPU local-store `memcmp` routine, optimized for SPU vector/scalar memory behavior while matching the standard libc contract.

## Important APIs/Data Structures
Defines function(s) `memcmp`. Includes `stddef.h`, `strncmp.h`. Notable helper calls/macros include `memcmp`, `_strncmp_internal`.

## Control Flow
The function handles trivial sizes, aligns or chunks local pointers as needed, performs the byte/word/vector operation, and returns the standard result value.

## Dependencies
Depends on SPU compiler intrinsics or local C helpers and the standard libc prototype for the memory routine.

## Integration Points
Overrides or supplements the generic newlib implementation for SPU local-store calls to `memcmp`.

## Risks
Risks include overlap semantics for memmove, signedness of comparison bytes, alignment assumptions, and compiler transforming loops into calls back to the same routine.

## Test/Build Signals
Build signals are successful SPU compilation without recursive libcalls. Runtime signals are standard libc memory tests over alignment, size, overlap, and byte-value cases.
