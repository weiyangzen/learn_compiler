# Research: sources/newlib-cygwin/newlib/libc/string/memcpy.c

## Purpose
Copies a non-overlapping memory range and returns the original destination pointer.

## Important APIs/Data Structures
Primary symbol(s): `memcpy`. Included interfaces: `_ansi.h`, `string.h`, `local.h`. Compile-time switches seen here: `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Control Flow
The optimized path uses aligned long-word copies and a four-word unrolled loop, then copies any tail bytes.

## Dependencies
Depends only on interfaces visible from its includes (`_ansi.h`, `string.h`, `local.h`). The private `local.h` macros provide alignment, block-size, and byte-detection helpers for optimized loops. Conditional behavior is selected by `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Integration Points
Integrated as a core memory primitive used both by applications and by other libc routines; optimized paths share `local.h` assumptions with neighboring memory/string files.

## Risks
Main risks are overlap rules, alignment assumptions, strict aliasing/word reads, exact return pointer semantics, and size-optimized versus speed-optimized divergence.

## Test/Build Signals
Build both optimized and size paths where possible; runtime tests should cover zero length, unaligned pointers, large aligned buffers, boundary bytes, and API-specific return values.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/memcpy.c` from work item `group_006663`. The source has 92 line(s); extracted symbols: `memcpy`.
