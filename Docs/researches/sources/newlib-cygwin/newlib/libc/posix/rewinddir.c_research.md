# Research: sources/newlib-cygwin/newlib/libc/posix/rewinddir.c

## Purpose
`rewinddir.c` implements fallback `rewinddir`, resetting a directory stream to the beginning.

## Important APIs/data structures
The public API is `void rewinddir(DIR *dirp)`. It calls `_seekdir(dirp, 0L)` and optionally uses `dirp->dd_lock` when `HAVE_DD_LOCK` is enabled.

## Control flow
The function optionally acquires the recursive directory lock, seeks the directory stream to offset zero, then releases the lock.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<sys/types.h>`, `<dirent.h>`, and `<sys/lock.h>`, and depends on `_seekdir` being provided by the fallback directory subsystem.

## Integration points
This function shares state with `opendir`, `readdir`, `telldir`, and `seekdir` implementations. It lets callers reread directory streams from the beginning.

## Risks
Correctness depends entirely on `_seekdir` resetting both kernel and buffer state consistently. No NULL validation is performed. Locking must match the same `DIR` lock initialized in `opendir.c`.

## Test/build signals
Tests should read some entries, call `rewinddir`, and verify the entries can be read again from the start. Lock-enabled builds should verify no deadlock when combined with `readdir` usage.
