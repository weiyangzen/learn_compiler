# Research: sources/uclibc-ng/libc/stdio/_cs_funcs.c

## Purpose
Provides the low-level seek callback for normal fd-backed stdio streams.

## Important APIs/Data Structures
`__stdio_seek(FILE *stream, __offmax_t *pos, int whence)` wraps `lseek64` and stores the resulting position.

## Control Flow
It calls `lseek64(stream->__filedes, *pos, whence)` and returns `0` on success or the negative result on failure.

## Dependencies
Depends on `_stdio.h` and `lseek64` availability through the libc environment.

## Integration Points
Used by `_stdio.h` `__SEEK` macro and stream positioning functions; custom streams bypass it via cookie seek callbacks.

## Risks
Large-file behavior depends on `__offmax_t` and `lseek64`; nonseekable fds must propagate errors correctly.

## Test/Build Signals
Tests should cover regular files, pipes/nonseekable fds, and large offsets under LFS configurations.
