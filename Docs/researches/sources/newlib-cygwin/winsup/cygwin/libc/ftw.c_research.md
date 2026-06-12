# Research: sources/newlib-cygwin/winsup/cygwin/libc/ftw.c

## Purpose

`ftw.c` implements the legacy POSIX `ftw()` directory-walk API as a small adapter over `fts`. It provides preorder traversal and invokes a user callback with classic `FTW_*` classifications.

## Important APIs/Data Structures

The public API is `ftw(const char *path, int (*fn)(const char *, const struct stat *, int), int nfds)`. It builds a two-entry path vector, consumes `FTS` and `FTSENT`, and maps `FTS_D`, `FTS_DNR`, `FTS_F`, `FTS_DEFAULT`, `FTS_NS`, `FTS_NSOK`, `FTS_SLNONE`, `FTS_SL`, and `FTS_DC` into `FTW_D`, `FTW_DNR`, `FTW_F`, `FTW_NS`, and `FTW_SL`.

## Control Flow

`ftw` opens an `fts` stream with `FTS_LOGICAL | FTS_COMFOLLOW | FTS_NOCHDIR`, then loops over `fts_read`. It skips postorder `FTS_DP`, fails on cycles by setting `errno = ELOOP`, calls the user callback for each relevant entry, and stops early when the callback returns nonzero. On exit it saves `errno`, closes the stream, and only replaces the result if close fails after an otherwise successful walk.

## Dependencies

Dependencies are `winsup.h`, `fts.h`, `ftw.h`, `sys/stat.h`, `errno.h`, and the local `fts.c` implementation. `nfds` is intentionally unused for Linux compatibility, with the stricter historical validation compiled out.

## Integration Points

`ftw` is a compatibility layer for applications that expect the old three-argument callback contract. Its behavior depends entirely on the `fts` traversal semantics and stat buffers supplied by `fts.c`.

## Risks

Risks center on semantic differences from other libcs: `nfds` is ignored, traversal is always logical with command-line symlink following, and only preorder directory callbacks are emitted. Callback errors are returned directly, so tests must distinguish user return values from traversal failures.

## Test/Build Signals

Build signals are successful compilation with `fts.c` and public `<ftw.h>`. Test signals should include callback order, symlink handling, unreadable directories, cycle detection returning `-1` with `ELOOP`, and preservation of callback return values.
