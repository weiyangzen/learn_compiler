# Research: sources/newlib-cygwin/winsup/cygwin/libc/nftw.c

## Purpose

`nftw.c` implements the POSIX `nftw()` API as a feature-aware wrapper over `fts`, adding depth mode, mount-boundary handling, physical versus logical walks, and `struct FTW` callback metadata.

## Important APIs/Data Structures

The public API is `nftw(const char *path, int (*fn)(const char *, const struct stat *, int, struct FTW *), int nfds, int ftwflags)`. It maps `FTW_CHDIR`, `FTW_MOUNT`, `FTW_PHYS`, and `FTW_DEPTH` into `FTS_*` flags and maps `FTSENT` states into `FTW_D`, `FTW_DNR`, `FTW_DP`, `FTW_F`, `FTW_NS`, `FTW_SL`, and `FTW_SLN`.

## Control Flow

`nftw` opens an `fts` stream with command-line symlink following, conditionally disables `FTS_NOCHDIR`, loops over `fts_read`, skips preorder or postorder directory entries depending on depth mode, fills `ftw.base` from path length and name length, fills `ftw.level`, calls the callback, and preserves `errno` across `fts_close` unless close is the first failure.

## Dependencies

Dependencies are `winsup.h`, `fts.h`, `ftw.h`, `sys/stat.h`, `errno.h`, and the local `fts.c` traversal implementation. `nfds` is ignored for Linux-compatible behavior.

## Integration Points

This is the modern file-tree API layer exposed to applications. Its exact traversal and stat behavior is inherited from `fts.c`, while the callback contract is defined by `<ftw.h>`.

## Risks

Risks include subtle differences from other libcs around ignored `nfds`, `FTW_CHDIR`, postorder depth semantics, and symlink classification. Cycles are surfaced as `ELOOP` failures rather than callback records.

## Test/Build Signals

Build signals are successful linkage with `fts.c`. Tests should cover `FTW_DEPTH`, `FTW_PHYS`, `FTW_MOUNT`, `FTW_CHDIR`, broken symlinks, callback stop values, base and level fields, and close-error preservation.
