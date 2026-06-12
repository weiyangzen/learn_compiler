# Research: sources/yasm/libyasm/xstrdup.c

## Purpose
Implements checked string duplication helpers backed by `yasm_xmalloc`.

## Important APIs/Data Structures
Defines `yasm__xstrdup(const char *)` and `yasm__xstrndup(const char *, size_t)`. Both allocate new owned strings and copy bytes with NUL termination.

## Control Flow
`yasm__xstrdup` computes `strlen(str)+1`, allocates, and copies the full string. `yasm__xstrndup` scans up to `max` or NUL, allocates `len+1`, copies that prefix, and writes a terminator.

## Dependencies
Depends on `util.h`, `coretype.h`, string functions, and `yasm_xmalloc`; conditionally cooperates with `WITH_DMALLOC` macro handling.

## Integration Points
Integrates with directive helpers and other code paths that need owned strings without manually checking allocation failure.

## Risks
Risks include NULL input not being accepted, caller ownership expectations, and `strlen(str)+1` overflow for impossible/extreme input sizes.

## Test/Build Signals
Build signal is libyasm compilation. Behavioral signal is duplicated strings surviving caller buffer changes and being freed through `yasm_xfree`.
