# Research: sources/uclibc-ng/libc/misc/statfs/fstatfs64.c

## Purpose

`fstatfs64.c` implements `fstatfs64`, returning filesystem statistics for an open file descriptor in a 64-bit `struct statfs64` buffer.

## Important APIs and Data Structures

Important APIs and data structures are `fstatfs64(int fd, struct statfs64 *buf)`, fallback `struct statfs`, external `__libc_fstatfs`, and the direct `INLINE_SYSCALL(fstatfs64, 3, fd, sizeof(*buf), buf)` path.

## Control Flow

If `__NR_fstatfs64` is unavailable, the function calls `__libc_fstatfs`, copies the 32-bit result out of the caller buffer into a local `struct statfs`, and assigns each field into the 64-bit buffer. If the syscall exists, it invokes the three-argument kernel ABI directly.

## Dependencies

It depends on `_lfs_64.h`, `<sys/statfs.h>`, `<sys/statvfs.h>`, `<sys/syscall.h>`, `INLINE_SYSCALL`, `and optional structure fields such as _STATFS_F_FRSIZE`.

## Integration Points

The file integrates large-file filesystem-stat support into libc and is used by `fstatvfs64.c` on Linux-specific builds.

## Risks

The fallback path relies on structure compatibility and field-by-field widening. New kernel fields or architecture-specific layout differences must be reflected in the copy logic.

## Test/Build Signals

Build signals are compilation on targets with and without `__NR_fstatfs64`. Tests should compare `fstatfs` and `fstatfs64` for a known descriptor and verify errno propagation on invalid descriptors.
