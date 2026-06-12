# Research: sources/uclibc-ng/libc/misc/dirent/opendir.c

## Purpose

`opendir.c` implements `opendir` and `fdopendir`, constructing a `DIR` stream around a directory file descriptor and allocating its getdents buffer.

## Important APIs/Data Structures

- Public APIs: `DIR *opendir(const char *name)` and `DIR *fdopendir(int fd)`.
- Helper: `fd_to_DIR(int fd, __blksize_t size)` allocates and initializes `struct __dirstream`.
- Uses `stat64/fstat64`, `open_not_cancel_2`, `fcntl`, `and O_CLOEXEC` handling.

## Control Flow

`fdopendir` validates that an existing fd refers to a directory and is not write-only, then delegates to `fd_to_DIR`. `opendir` opens the path with directory and close-on-exec flags, verifies the descriptor, applies `FD_CLOEXEC` when needed, allocates the stream and buffer, and closes the fd if allocation fails.

## Dependencies

It depends on filesystem syscalls, `not-cancel.h`, `<dirent.h>`, `<sys/stat.h>`, `<fcntl.h>`, `and dirstream.h`.

## Integration Points

It creates the stream consumed by `readdir`, `rewinddir`, `seekdir`, `telldir`, `dirfd`, `closedir`, `and scandir`.

## Risks

Without `O_DIRECTORY`, a stat/open race is acknowledged. Allocation failures must close descriptors to avoid leaks. Buffer sizing relies on filesystem block size but clamps to at least 512 bytes.

## Test/Build Signals

Tests should cover non-directory paths, write-only descriptors, close-on-exec behavior, allocation failure if injectable, and normal read/close cycles. Build signal is `libc_hidden_def(opendir)`.
