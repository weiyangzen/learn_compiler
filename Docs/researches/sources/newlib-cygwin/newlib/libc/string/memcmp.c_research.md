# Research: sources/newlib-cygwin/newlib/libc/string/memcmp.c

## Purpose
Compares two bounded memory ranges lexicographically by unsigned byte value.

## Important APIs/Data Structures
Primary symbol(s): `memcmp`. Included interfaces: `string.h`, `local.h`. Compile-time switches seen here: `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Control Flow
The optimized path compares aligned word chunks for equality before returning the exact byte difference from a byte loop.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`, `local.h`). The private `local.h` macros provide alignment, block-size, and byte-detection helpers for optimized loops. Conditional behavior is selected by `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Integration Points
Integrated as a core memory primitive used both by applications and by other libc routines; optimized paths share `local.h` assumptions with neighboring memory/string files.

## Risks
Main risks are overlap rules, alignment assumptions, strict aliasing/word reads, exact return pointer semantics, and size-optimized versus speed-optimized divergence.

## Test/Build Signals
Build both optimized and size paths where possible; runtime tests should cover zero length, unaligned pointers, large aligned buffers, boundary bytes, and API-specific return values.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/memcmp.c` from work item `group_006663`. The source has 95 line(s); extracted symbols: `memcmp`.
