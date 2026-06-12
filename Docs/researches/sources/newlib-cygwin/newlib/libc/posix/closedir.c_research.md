# Research: sources/newlib-cygwin/newlib/libc/posix/closedir.c

## Purpose
`closedir.c` implements the fallback `closedir` for configurations that do not have a target-provided `opendir` family.

## Important APIs/data structures
The public API is `int closedir(DIR *dirp)`. It uses the `DIR` fields `dd_fd`, `dd_buf`, and optionally `dd_lock`. It calls external `_cleanupdir(DIR *)`, `close`, `free`, and lock helpers when `HAVE_DD_LOCK` is enabled.

## Control flow
The function optionally acquires the directory recursive lock, closes the underlying file descriptor, calls `_cleanupdir`, frees the directory buffer, releases and closes the lock if present, frees the `DIR` object, and returns the result from `close`.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<dirent.h>`, `<stdlib.h>`, `<unistd.h>`, and `<sys/lock.h>`, and depends on the fallback `DIR` layout and `_cleanupdir` implementation from the same directory subsystem.

## Integration points
This function pairs with fallback `opendir.c`, `readdir.c`, `rewinddir.c`, and related directory functions. It is used by glob, nftw, and application code when target directory primitives are not supplied.

## Risks
After `_cleanupdir` and buffer freeing, no further access to `dirp` fields is safe except the guarded lock handling that occurs before final free. If `close` fails, resources are still freed, which matches typical `closedir` behavior but can surprise callers. Lock lifetime must match initialization in `opendir.c`.

## Test/build signals
Tests should open and close directories, verify descriptor closure, and exercise repeated close failure handling at the API level. Threaded builds with `HAVE_DD_LOCK` should verify lock init/close symmetry.
