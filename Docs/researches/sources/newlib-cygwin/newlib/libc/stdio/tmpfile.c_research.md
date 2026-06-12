# Research: sources/newlib-cygwin/newlib/libc/stdio/tmpfile.c

## Purpose

`tmpfile.c` implements `tmpfile()` and its reentrant form `_tmpfile_r()`. It creates an unnamed temporary `FILE *` by generating a candidate path, opening it exclusively, converting the descriptor to stdio, and immediately removing the directory entry.

## Important APIs and Data Structures

- `_tmpfile_r(struct _reent *)` is the real implementation.
- `tmpfile()` is compiled when `_REENT_ONLY` is not set and delegates through `_REENT`.
- A stack `char buf[L_tmpnam]` stores the candidate path returned by `_tmpnam_r()`.
- `FILE *fp`, integer `fd`, and saved errno `e` carry the open/fdopen/remove state.

## Control Flow

The function loops over `_tmpnam_r()` and `_open_r()` until either exclusive creation succeeds or open fails for a reason other than `EEXIST`. The open mode is `O_RDWR | O_CREAT | O_EXCL | O_BINARY` with user read/write permissions. On success, `_fdopen_r()` wraps the descriptor as `"wb+"`. If wrapping fails, the descriptor is closed. In all success and fdopen-failure paths after creation, `_remove_r()` unlinks the temporary path, and the saved errno is restored afterward.

## Dependencies

The file depends on `reent.h`, stdio internals, `errno.h`, `fcntl.h`, and `sys/stat.h`. Runtime dependencies are `_tmpnam_r`, `_open_r`, `_fdopen_r`, `_close_r`, `_remove_r`, `_REENT_ERRNO`, and `O_BINARY` normalization.

## Integration Points

This implementation integrates with `tmpnam.c` for name generation and with newlib's reentrant syscall wrappers. It returns a normal `FILE *` that the rest of stdio owns after `_fdopen_r()` succeeds.

## Risks

The name-generation API is inherently race-prone, but `_tmpfile_r()` mitigates collisions with `O_EXCL` and retries on `EEXIST`. Error preservation around `_remove_r()` is important because unlinking an already-open temporary must not hide the result of `_fdopen_r()`. Targets without a working unlink-on-open model may preserve the file longer than callers expect.

## Test and Build Signals

Build signals are successful compilation with and without `_REENT_ONLY`, and with hosts that do or do not define `O_BINARY`. Runtime signals include retrying on existing names, returning `NULL` with errno on open failure, closing descriptors on `_fdopen_r()` failure, and creating a read/write binary stream whose path is removed immediately.
