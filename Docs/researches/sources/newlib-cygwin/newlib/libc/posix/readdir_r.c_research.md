# Research: sources/newlib-cygwin/newlib/libc/posix/readdir_r.c

## Purpose
`readdir_r.c` implements the legacy reentrant fallback `readdir_r`, copying the next directory entry into caller-provided storage.

## Important APIs/data structures
The public API is `int readdir_r(DIR *dirp, struct dirent *dp, struct dirent **dpp)`. It uses the same `DIR` fields and `getdents` refill mechanism as `readdir.c`, then copies the current record with `memcpy` bounded by `MIN(d_reclen, sizeof(struct dirent))`.

## Control flow
The function optionally locks the directory, refills on `dd_loc == 0`, returns end-of-directory as `0` with `*dpp = NULL`, returns `errno` on negative `getdents`, validates `d_reclen`, copies the record, advances `dd_loc`, skips zero-inode entries, releases the lock, sets `*dpp = dp`, and returns zero.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<dirent.h>`, `<errno.h>`, `<string.h>`, and `<sys/param.h>` for `MIN`, and depends on `getdents` plus the fallback `DIR` layout.

## Integration points
This source complements `readdir.c` for callers requiring the older reentrant API. It shares directory stream state with other fallback directory functions.

## Risks
`readdir_r` is generally deprecated because caller-provided buffer sizing is error-prone. This implementation truncates copies to `sizeof(struct dirent)`, which may not preserve variable-length names if the target layout exceeds that size. It returns `-1` for malformed records rather than a standard errno value.

## Test/build signals
Tests should cover end-of-directory, normal entries, zero-inode skips, getdents errors, malformed record lengths, and ensuring `*dpp` is set correctly. Build signals include availability of `MIN` and `getdents`.
