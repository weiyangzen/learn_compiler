# Research: sources/newlib-cygwin/newlib/libc/stdio64/fopen64.c

## Purpose
`fopen64.c` opens a named file as a large-file-aware `FILE *` stream.

## Important APIs/Data Structures
`_fopen64_r(struct _reent *, const char *, const char *)` is the reentrant API and `fopen64` is emitted outside `_REENT_ONLY`. It sets `FILE` methods to `__sread`, `__swrite64`, `__sseek`, `__sseek64`, and `__sclose`, and marks `__SL64`.

## Control Flow
The worker parses mode flags with `__sflags`, allocates a stream with `__sfp`, opens the path through `_open64_r`, releases the stream on open failure, locks the stream, installs descriptor and method fields, seeks to end for append mode, applies text-mode flags under `__SCLE`, marks large-file state, unlocks, and returns the stream.

## Dependencies
It depends on `stdio.h`, `errno.h`, `local.h`, `fcntl.h`, `sys/lock.h`, `__sflags`, `__sfp`, `_open64_r`, `_fseeko64_r`, and stdio file operation callbacks.

## Integration Points
This is the primary constructor for stdio64 streams. `ftello64`, `fseeko64`, `fgetpos64`, and `fsetpos64` key off the `__SL64` marker and `_seek64` callback installed here.

## Risks
Open failure must release the allocated `FILE` and close its recursive lock. Append mode depends on a successful seek to end but does not explicitly fail the open if that seek fails. Builds without `__LARGE64_FILES` omit all code in this file.

## Test/Build Signals
Tests should cover invalid mode strings, open failure cleanup, append positioning, text-mode flagging, and offsets beyond 2GB on platforms with `_open64_r`/`_lseek64_r` support.
