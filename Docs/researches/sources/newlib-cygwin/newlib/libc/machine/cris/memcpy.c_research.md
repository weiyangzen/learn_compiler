# Research: sources/newlib-cygwin/newlib/libc/machine/cris/memcpy.c

## Purpose
Provides a CRIS-specific `memcpy` optimized in C/inline assembly for the target’s alignment and instruction behavior.

## Important APIs/Data Structures
Exports `memcpy(void *, const void *, size_t)`. Important data structures are raw byte/word pointers and loop counters; implementation details use CRIS-friendly copy primitives and alignment checks.

## Control Flow
The routine handles small or unaligned copies bytewise and uses wider copies when alignment and length allow, then returns the original destination pointer.

## Dependencies
Depends on CRIS compiler support and standard libc types. It may rely on CRIS unaligned-access behavior or inline assembly if present in the file.

## Integration Points
Built by the CRIS machine make fragment as the libc `memcpy` override. Other libc and user code route through this symbol.

## Risks
Risks include overlap misuse because `memcpy` need not be safe for overlapping regions, alignment assumptions, and preserving the exact return value after pointer increments.

## Test/Build Signals
Build under CRIS and compare against generic `memcpy` tests for zero length, small sizes, all alignments, and large buffers. Overlap behavior should be tested through `memmove`, not required here.
