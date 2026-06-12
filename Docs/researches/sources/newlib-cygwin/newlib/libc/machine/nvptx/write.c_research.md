# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/write.c

## Purpose

`write.c` implements NVPTX `write` for stdout and stderr by printing each byte through `printf`.

## Important APIs and Data Structures

The exported API is `ssize_t write(int fd, const void *buf, size_t count)`. It uses `errno = EBADF` for unsupported file descriptors.

## Control Flow

The function rejects descriptors other than 1 and 2. For stdout/stderr, it loops over `count` bytes and calls `printf("%c", b[i])`, then returns `count`.

## Dependencies

It depends on `<stdlib.h>`, `<stdio.h>`, `<unistd.h>`, `<errno.h>`, and the local `printf`/device `vprintf` path.

## Integration Points

This is the syscall-like backend used by tiny output paths and generic libc code that writes to standard streams on NVPTX.

## Risks

Per-byte `printf` is expensive and may interleave under parallel execution. Binary data is treated as characters, and write errors after the fd check are not detected.

## Test and Build Signals

Build signals are resolution of `write` references. Runtime tests should check fd 1, fd 2, invalid fd errno, byte counts, and output ordering expectations.
