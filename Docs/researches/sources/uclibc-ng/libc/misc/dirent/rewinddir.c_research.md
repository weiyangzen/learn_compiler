# Research: sources/uclibc-ng/libc/misc/dirent/rewinddir.c

## Purpose

`rewinddir.c` implements `rewinddir`, resetting a directory stream to the beginning.

## Important APIs/Data Structures

- Public API: `void rewinddir(DIR *dir)`.
- Data reset: `dd_nextoff`, `dd_nextloc`, `and dd_size` are set to zero.
- Uses `lseek(dd_fd, 0, SEEK_SET)` under the stream lock.

## Control Flow

The function rejects null input with `EBADF`, locks the stream, seeks the descriptor to offset zero, clears buffered-read state, and unlocks.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `<unistd.h>`, `and dirstream.h`.

## Integration Points

It integrates with `readdir` by invalidating buffered state after the kernel directory offset is reset.

## Risks

The code ignores `lseek` failure, so unusual directory descriptors may leave the stream state inconsistent with the kernel offset. Concurrent use must respect the stream lock.

## Test/Build Signals

Tests should read entries, rewind, and confirm iteration restarts. Error tests should pass null and inspect errno.
