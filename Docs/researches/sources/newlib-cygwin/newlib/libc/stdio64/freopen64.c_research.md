# Research: sources/newlib-cygwin/newlib/libc/stdio64/freopen64.c

## Purpose
`freopen64.c` reuses an existing `FILE *` object for a large-file stream, either by opening a new path or modifying the existing descriptor when `file == NULL`.

## Important APIs/Data Structures
`_freopen64_r(struct _reent *, const char *, const char *, FILE *)` and optional `freopen64` are the public APIs. It resets many `FILE` fields, frees stdio buffers, installs stdio64 callbacks, and marks `__SL64`.

## Control Flow
The function initializes and locks the stream, parses mode flags, flushes pending writes, closes the previous descriptor when replacing a file, opens a new descriptor with `_open64_r` or validates/modifies the old descriptor with `_fcntl_r`, frees old buffers and ungetc/line buffers, clears orientation and multibyte state, releases the stream on failure, or installs the new descriptor and callbacks on success.

## Dependencies
It depends on `time.h`, `stdio.h`, `string.h`, `errno.h`, `fcntl.h`, `stdlib.h`, `sys/lock.h`, `local.h`, `_open64_r`, `_fcntl_r`, `_fflush_r`, `_free_r`, `FREEUB`, `FREELB`, `__sread`, `__swrite64`, `__sseek`, `__sseek64`, and `__sclose`.

## Integration Points
It supports redirection of standard streams and retargeting existing stream objects while preserving the `FILE *` identity expected by callers.

## Risks
The function intentionally ignores close/flush failures in some paths, but must preserve the open error in `errno`. Lock ordering is delicate because it mixes stream locks, sfp locks, and thread-cancellation guards. `file == NULL` requires `HAVE_FCNTL`; otherwise modification fails.

## Test/Build Signals
Tests should cover redirecting `stdin`/`stdout`, failure after invalid mode, `file == NULL` mode changes, buffer cleanup, orientation reset, and successful 64-bit seeking after reopening.
