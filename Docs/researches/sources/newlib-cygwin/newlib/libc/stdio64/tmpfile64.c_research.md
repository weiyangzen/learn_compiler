# Research: sources/newlib-cygwin/newlib/libc/stdio64/tmpfile64.c

## Purpose
`tmpfile64.c` creates a temporary binary update stream capable of large-file positioning.

## Important APIs/Data Structures
`_tmpfile64_r(struct _reent *)` and optional `tmpfile64(void)` are exported. It uses `L_tmpnam`, `_tmpnam_r`, `_open64_r`, `_fdopen64_r`, `_remove_r`, and `_close_r`.

## Control Flow
The worker repeatedly generates a temporary name and attempts `_open64_r` with `O_RDWR | O_CREAT | O_EXCL | O_BINARY` until it succeeds or fails for a reason other than `EEXIST`. It wraps the descriptor with `_fdopen64_r("wb+")`, saves `errno`, closes the descriptor if wrapping failed, unlinks the name, restores `errno`, and returns the stream or `NULL`.

## Dependencies
It depends on `stdio.h`, `reent.h`, `errno.h`, `fcntl.h`, `sys/stat.h`, large-file descriptor support, and binary-mode `O_BINARY` where available.

## Integration Points
This file composes name generation, large-file open, fd-to-stream wrapping, and unlink-on-open behavior into the stdio64 temporary-file API.

## Risks
`tmpnam`-style name generation has inherent race considerations, mitigated here with `O_EXCL` but still tied to temporary-name policy. Unlink failures are ignored. The final `errno` is restored from the stream-open phase, so remove errors are hidden.

## Test/Build Signals
Tests should confirm unique creation after `EEXIST`, binary read/write behavior, automatic unlinking, descriptor close on `_fdopen64_r` failure, and large-file seeking.
