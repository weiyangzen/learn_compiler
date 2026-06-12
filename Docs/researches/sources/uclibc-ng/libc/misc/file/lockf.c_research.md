# Research: sources/uclibc-ng/libc/misc/file/lockf.c

## Purpose

`lockf.c` implements the POSIX `lockf` convenience API on top of `fcntl` byte-range locks using `off_t` lengths.

## Important APIs/Data Structures

- Public API: `int lockf(int fd, int cmd, off_t len)`.
- Data structure: `struct flock with l_whence = SEEK_CUR`, `l_start = 0`, `and l_len = len`.
- Commands: `F_TEST`, `F_ULOCK`, `F_LOCK`, `and F_TLOCK map to F_GETLK`, `F_SETLK`, `or F_SETLKW`.

## Control Flow

The function zeroes a `struct flock`, sets the range relative to the current file position, switches on the lockf command, and either probes for conflicting locks or performs unlock/blocking/nonblocking write-lock operations through `fcntl`. Invalid commands set `EINVAL`.

## Dependencies

It depends on `<features.h>`, `<sys/types.h>`, `<fcntl.h>`, `<unistd.h>`, `<errno.h>`, `and <string.h>`.

## Integration Points

It integrates the simpler `lockf` ABI with the kernel's `fcntl` record-locking interface and is exported with hidden libc visibility.

## Risks

Record locks are process-associated and advisory, so semantics can surprise callers. `F_TEST` reports locks held by other processes only; locks held by the same process are treated as available. Current-file-position-relative ranges depend on fd offset at call time.

## Test/Build Signals

Tests should cover each command, invalid commands, blocking/nonblocking conflict behavior using multiple processes, and hidden symbol build output.
