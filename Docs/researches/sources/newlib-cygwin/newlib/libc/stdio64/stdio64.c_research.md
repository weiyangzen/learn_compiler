# Research: sources/newlib-cygwin/newlib/libc/stdio64/stdio64.c

## Purpose
`stdio64.c` defines the low-level large-file seek and write callbacks installed in stdio64 `FILE` objects.

## Important APIs/Data Structures
`__sseek64(struct _reent *, void *, _fpos64_t, int)` performs descriptor seeks and updates stream offset flags. `__swrite64(struct _reent *, void *, const char *, size)` writes bytes and honors append/text-mode behavior.

## Control Flow
`__sseek64` calls `_lseek64_r`, clears `__SOFF` on failure, or stores the returned offset and sets `__SOFF` on success. `__swrite64` seeks to end for append streams, clears cached offset state, optionally switches `__SCLE` streams to binary mode, writes with `_write_r`, restores text mode if needed, and returns the write result.

## Dependencies
It depends on `stdio.h`, `sys/types.h`, `fcntl.h`, `sys/unistd.h`, `errno.h`, `local.h`, `_lseek64_r`, `_write_r`, `setmode`, `O_BINARY`, and stream flags `__SAPP`, `__SOFF`, and `__SCLE`.

## Integration Points
These callbacks are installed by `fopen64`, `fdopen64`, and `freopen64`, making normal stdio buffering call 64-bit descriptor operations when seeking or writing.

## Risks
Append writes deliberately invalidate cached offsets, so callers must not rely on `_offset` after writes. Text-mode switching is platform-dependent and can affect descriptor state. The file is compiled only under `__LARGE64_FILES`.

## Test/Build Signals
Tests should verify `_offset` caching after seeks, append writes landing at EOF, large offsets via `_lseek64_r`, and text-mode conversion behavior under `__SCLE` targets.
