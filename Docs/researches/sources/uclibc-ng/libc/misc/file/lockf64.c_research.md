# Research: sources/uclibc-ng/libc/misc/file/lockf64.c

## Purpose

`lockf64.c` implements the large-file `lockf64` API, mapping 64-bit lengths to the available `fcntl` locking interface.

## Important APIs/Data Structures

- Public API: `int lockf64(int fd, int cmd, off64_t len64)`.
- Uses `struct flock`, optionally remapped to `flock64` and `fcntl64` when `__NR_fcntl64` exists.
- Checks whether `len64` is representable as `off_t`, returning `EOVERFLOW` when not.

## Control Flow

The function casts `len64 to off_t`, `rejects overflow`, `initializes a struct flock for a current-position-relative range`, `maps F_TEST`, `F_ULOCK`, `F_LOCK`, `and F_TLOCK to the corresponding fcntl operation`, `and calls fcntl or fcntl64` depending on syscall support.

## Dependencies

It depends on `<_lfs_64.h>`, `<sys/types.h>`, `<unistd.h>`, `<fcntl.h>`, `<errno.h>`, `<string.h>`, `and <sys/syscall.h>`.

## Integration Points

It integrates large-file callers with advisory record locking and is kept in `libc-nomulti-y` by the file Makefile for no-multi builds.

## Risks

The explicit representability check means not every `off64_t` length can be locked if the selected `struct flock` path is narrower. As with `lockf`, advisory and process-associated lock semantics apply.

## Test/Build Signals

Tests should cover overflow lengths, each command, conflict behavior, and builds with/without `__NR_fcntl64`.
