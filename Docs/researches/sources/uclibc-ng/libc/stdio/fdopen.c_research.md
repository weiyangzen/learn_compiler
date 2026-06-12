# Research: sources/uclibc-ng/libc/stdio/fdopen.c

## Purpose
Implements `fdopen`, wrapping an existing file descriptor in a `FILE` stream.

## Important APIs/Data Structures
`fdopen(int filedes, const char *mode)` reads current fd flags with `fcntl(F_GETFL)` and calls `_stdio_fopen(cur_mode, mode, NULL, filedes)`.

## Control Flow
If `fcntl` succeeds, control is delegated to `_stdio_fopen` for mode compatibility and stream setup; otherwise NULL is returned.

## Dependencies
Depends on `_stdio.h`, `fcntl`, `and _stdio_fopen` fd-adoption logic.

## Integration Points
Public API for turning OS fds into stdio streams; shares all buffering/open-list behavior with normal `fopen`.

## Risks
Mode mismatch and append-flag synchronization are handled in `_stdio_fopen`; this wrapper must not allocate before fd validation.

## Test/Build Signals
Tests should cover read/write fd compatibility, invalid fd, append mode, close behavior, and large-file flag propagation.
