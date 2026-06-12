# Research: sources/newlib-cygwin/newlib/libc/posix/ftw.c

## Purpose
`ftw.c` implements the legacy `ftw` API as a thin wrapper around `nftw` for fallback directory configurations.

## Important APIs/data structures
The public API is `int ftw(const char *path, int (*fn)(const char *, const struct stat *, int), int fd_limit)`. It casts the three-argument callback to the four-argument `nftw` callback type and passes `FTW_PHYS`.

## Control flow
The function immediately calls `nftw(path, cast_fn, fd_limit, FTW_PHYS)` and returns its result.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<ftw.h>` and depends on `nftw.c` being present.

## Integration points
This wrapper provides the older file-tree-walk API while sharing traversal implementation with `nftw`. It is included in the base POSIX source set when fallback directory support is active.

## Risks
The source explicitly notes that calling a function through a pointer type with one extra argument is undefined by C, though it works on expected targets. Callback ABI incompatibility is the primary risk.

## Test/build signals
Tests should verify `ftw` traverses regular files and directories and forwards callback return values. ABI smoke tests on target architectures should confirm the callback cast behaves as intended.
