# Research: sources/uclibc-ng/libc/misc/dirent/seekdir.c

## Purpose

`seekdir.c` implements `seekdir`, repositioning a directory stream to a previously reported directory offset.

## Important APIs/Data Structures

- Public API: `void seekdir(DIR *dir, long int offset)`.
- Data fields: updates `dd_nextoff`, clears `dd_size` and `dd_nextloc`.
- Uses `lseek(dd_fd, offset, SEEK_SET)` under the stream lock.

## Control Flow

The function validates input, locks the stream, seeks the underlying descriptor, stores the returned offset in `dd_nextoff`, invalidates the current buffer, and unlocks.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `<unistd.h>`, `and dirstream.h`.

## Integration Points

It pairs with `telldir` and `readdir`, allowing callers to save and restore positions in the directory stream.

## Risks

The code does not report `lseek` failure to callers because the API is void; a failed seek can leave `dd_nextoff` as `-1` and force later reads from an invalid position.

## Test/Build Signals

Tests should save offsets with `telldir`, seek back, and verify subsequent `readdir` behavior. Null input should set `EBADF`.
