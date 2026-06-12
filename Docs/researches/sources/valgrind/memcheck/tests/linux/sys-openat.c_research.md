# Research: sources/valgrind/memcheck/tests/linux/sys-openat.c

## Purpose
Regression test for correct `openat` directory-fd checking, based on KDE bug 307103.

## Important APIs/data structures
Uses `open`, `openat`, `AT_FDCWD`, and file descriptor constants with `_GNU_SOURCE`.

## Control flow
Opens `/tmp` as a directory fd, then calls `openat` with a valid relative path, a bogus fd with an absolute path, `AT_FDCWD`, and finally a bogus fd with a relative path.

## Dependencies
Requires Linux `openat` support and access to `/tmp`.

## Integration points
Targets Valgrind's syscall wrapper rule that `dirfd` should only matter for relative paths.

## Risks
The test intentionally ignores return values. File existence is not important; the diagnostic behavior is tied to argument validation.

## Test/build signals
Only the bogus fd combined with relative path should trigger the Valgrind warning; absolute paths and `AT_FDCWD` should not.
