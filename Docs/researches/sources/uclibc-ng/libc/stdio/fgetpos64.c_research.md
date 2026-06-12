# Research: sources/uclibc-ng/libc/stdio/fgetpos64.c

## Purpose
Selector file that builds `fgetpos64` from `fgetpos.c` for large-file offsets.

## Important APIs/Data Structures
Defines `__DO_LARGEFILE`, `maps fgetpos to fgetpos64`, `fpos_t to fpos64_t`, `and FTELL to ftello64`, `then includes fgetpos.c`.

## Control Flow
Compile-time macro substitution reuses the same control flow as `fgetpos.c` with 64-bit position types.

## Dependencies
Depends on `fgetpos.c`, `_stdio.h`, and large-file support symbols.

## Integration Points
Provides the large-file positioning API without duplicating implementation logic.

## Risks
Macro remapping must happen before include; wrong order causes ABI or symbol mismatches.

## Test/Build Signals
Build should export `fgetpos64`; tests should seek/tell beyond 32-bit offsets where supported.
