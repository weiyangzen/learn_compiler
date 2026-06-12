# Research: sources/newlib-cygwin/newlib/libc/stdio64/fdopen64.c

## Purpose
`fdopen64.c` turns an existing file descriptor into a large-file-aware `FILE *` stream.

## Important APIs/Data Structures
`_fdopen64_r(struct _reent *, int, const char *)` is the reentrant worker and `fdopen64(int, const char *)` is the non-reentrant wrapper. It configures `FILE` callbacks `_read`, `_write`, `_seek`, `_seek64`, and `_close`, and marks streams with `__SL64`.

## Control Flow
The function parses mode flags with `__sflags`, optionally validates requested access against descriptor flags via `_fcntl_r(F_GETFL)`, allocates a stream with `__sfp`, locks it, sets append status with `F_SETFL` when needed, installs descriptor/callback fields, handles text/binary mode under `__SCLE`, marks `__SL64`, unlocks, and returns the stream.

## Dependencies
It depends on `sys/types.h`, `sys/fcntl.h`, `stdio.h`, `errno.h`, `local.h`, `_syslist.h`, `sys/lock.h`, `__sflags`, `__sfp`, `_fcntl_r`, `__sread`, `__swrite64`, `__sseek`, `__sseek64`, and `__sclose`.

## Integration Points
This file integrates existing OS descriptors with stdio64 positioning and writing. `tmpfile64` uses it after creating a descriptor, and callers can use it to wrap descriptors opened outside `fopen64`.

## Risks
Without `HAVE_FCNTL`, mode compatibility cannot be checked. Append streams rely on both descriptor `O_APPEND` and stdio `__SAPP` semantics. Text-mode handling under `__SCLE` can change descriptor state globally.

## Test/Build Signals
Tests should cover wrapping read-only, write-only, read-write, append, and invalid descriptors, plus `ftello64`/`fseeko64` behavior proving `__SL64` and `_seek64` were installed.
