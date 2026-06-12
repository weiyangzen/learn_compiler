# Research: sources/uclibc-ng/libc/stdio/_WRITE.c

## Purpose
Implements raw write-side transfer from a `FILE` stream to the backing fd or custom write callback.

## Important APIs/Data Structures
`__stdio_WRITE(FILE *stream, const unsigned char *buf, size_t bufsize)` returns bytes accepted and sets stream error state on failure.

## Control Flow
It loops in chunks no larger than `SSIZE_MAX`, calls `__WRITE`, advances on success, and on transient `EINTR`/`EAGAIN` may preserve data in the stdio buffer; hard errors discard unwritten data.

## Dependencies
Depends on `_stdio.h`, `write`, errno values, buffering macros, and custom stream write hooks.

## Integration Points
Used by `_wcommit.c`, `_fwrite.c`, `fflush.c`, narrow/wide formatted output, and unbuffered output paths.

## Risks
Partial-write and transient-error behavior is subtle; incorrect buffering can duplicate or lose output after recovery.

## Test/Build Signals
Tests should simulate partial writes, `EINTR`, `EAGAIN`, `hard EBADF`, line-buffer behavior, and custom write callbacks.
