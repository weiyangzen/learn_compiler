# Research: sources/uclibc-ng/libc/misc/dirent/dirfd.c

## Purpose

`dirfd.c` implements `dirfd`, exposing the underlying file descriptor held by a directory stream.

## Important APIs/Data Structures

- Public API: `int dirfd(DIR *dir)`.
- Data: reads `struct __dirstream.dd_fd`.
- Error path: sets `EBADF` for null or invalid streams.

## Control Flow

The function checks that the `DIR *` is non-null and `dd_fd` is not `-1`, then returns the descriptor. It performs no locking because it only reads the current descriptor field.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `and dirstream.h`.

## Integration Points

It lets callers integrate directory streams with fd-based APIs such as `fcntl`, `fstat`, `and openat`-style workflows.

## Risks

If another thread closes the directory concurrently, the unlocked read can race with `closedir`. Callers must treat the returned descriptor as borrowed from the stream.

## Test/Build Signals

Tests should validate `EBADF` for null input and that `dirfd(opendir(path))` returns a valid directory descriptor. Build signal is `libc_hidden_def(dirfd)`.
