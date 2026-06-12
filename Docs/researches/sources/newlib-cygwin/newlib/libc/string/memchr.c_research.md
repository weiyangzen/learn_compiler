# Research: sources/newlib-cygwin/newlib/libc/string/memchr.c

## Purpose
Finds the first matching byte in a bounded memory range.

## Important APIs/Data Structures
Primary symbol(s): `memchr`. Included interfaces: `_ansi.h`, `string.h`, `limits.h`, `local.h`. Compile-time switches seen here: `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Control Flow
The fast path aligns the source pointer, tests word-sized chunks with `DETECT_CHAR`, and falls back to a byte loop for the exact return address.

## Dependencies
Depends only on interfaces visible from its includes (`_ansi.h`, `string.h`, `limits.h`, `local.h`). The private `local.h` macros provide alignment, block-size, and byte-detection helpers for optimized loops. Conditional behavior is selected by `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Integration Points
Integrated as a core memory primitive used both by applications and by other libc routines; optimized paths share `local.h` assumptions with neighboring memory/string files.

## Risks
Main risks are overlap rules, alignment assumptions, strict aliasing/word reads, exact return pointer semantics, and size-optimized versus speed-optimized divergence.

## Test/Build Signals
Build both optimized and size paths where possible; runtime tests should cover zero length, unaligned pointers, large aligned buffers, boundary bytes, and API-specific return values.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/memchr.c` from work item `group_006663`. The source has 99 line(s); extracted symbols: `memchr`.
