# Research: sources/uclibc-ng/libc/misc/file/isfdtype.c

## Purpose

`isfdtype.c` implements `isfdtype`, testing whether a file descriptor's `st_mode` has a requested file type.

## Important APIs/Data Structures

- Public API: `int isfdtype(int fildes, int fdtype)`.
- Uses `struct stat64` and `fstat64`.
- Preserves the caller's errno across successful `fstat64`.

## Control Flow

The function saves errno, calls `fstat64`, restores the saved errno, returns the `fstat64` error result if nonzero, and otherwise compares `(st.st_mode & S_IFMT)` with the requested descriptor type.

## Dependencies

It depends on `<errno.h>`, `<sys/stat.h>`, `<sys/socket.h>`, `<sys/types.h>`, `and <_lfs_64.h>`.

## Integration Points

It provides a libc helper for applications that need descriptor type checks without consuming or changing descriptor state.

## Risks

The function deliberately restores errno even after failed `fstat64`, so callers must rely on the return value and may not see the kernel errno. The requested `fdtype` must be a valid `S_IF*` mode value.

## Test/Build Signals

Tests should pass regular files, directories, sockets if available, and invalid descriptors, checking both return values and errno preservation.
