# Research: sources/uclibc-ng/libc/misc/dirent/telldir.c

## Purpose

`telldir.c` implements `telldir`, returning the saved offset of the next directory entry.

## Important APIs/Data Structures

- Public API: `long int telldir(DIR *dir)`.
- Data: reads `struct __dirstream.dd_nextoff`.
- Error path: sets `EBADF` and returns `-1` for null streams.

## Control Flow

The function checks for null input and otherwise returns `dd_nextoff`, which `readdir` updates from each record's `d_off`.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `<unistd.h>`, `and dirstream.h`.

## Integration Points

It integrates with `seekdir` as the offset source used to restore directory positions.

## Risks

The returned offset is meaningful only for the same directory stream and filesystem semantics. It is read without locking, so concurrent stream mutation can race.

## Test/Build Signals

Tests should compare `telldir` values before and after reads and use them with `seekdir`. Null input should set `EBADF`.
