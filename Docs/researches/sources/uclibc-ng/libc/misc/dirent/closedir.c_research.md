# Research: sources/uclibc-ng/libc/misc/dirent/closedir.c

## Purpose

`closedir.c` implements `closedir`, releasing a uClibc directory stream, its read buffer, and the underlying file descriptor.

## Important APIs/Data Structures

- Public API: `int closedir(DIR *dir)`.
- Data structure: `struct __dirstream fields dd_fd`, `dd_buf`, `and dd_lock`.
- Uses `close_not_cancel` to close the descriptor outside cancellation semantics.

## Control Flow

The function rejects null streams and streams whose `dd_fd` is already `-1`. It locks the stream, copies and invalidates `dd_fd`, unlocks, frees `dd_buf` and the stream object, and closes the saved descriptor.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `<stdlib.h>`, `<unistd.h>`, `not-cancel.h`, `and dirstream.h`.

## Integration Points

It is the cleanup partner for `opendir` and `fdopendir`; `scandir` also calls it after enumeration.

## Risks

Double-close or use-after-close callers receive `EBADF` only while the stream object is still valid. After freeing, external stale pointers are unsafe. Close errors are returned after memory is already freed.

## Test/Build Signals

Tests should cover null input, normal `opendir`/`closedir`, descriptor invalidation, and close-error propagation. Build signal is `libc_hidden_def(closedir)`.
