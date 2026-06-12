# Research: sources/newlib-cygwin/newlib/libc/posix/seekdir.c

## Purpose
Provides the public `seekdir` wrapper for fallback directory streams.

## Important APIs/Data Structures
`seekdir(DIR *, long)` and the private `_seekdir` implementation shared from `telldir.c`.

## Control Flow
The wrapper acquires the recursive directory lock when configured, delegates the actual cookie lookup and repositioning to `_seekdir`, and releases the lock.

## Dependencies
`dirent.h`, `sys/lock.h`, and the private fallback directory layout that exposes `dd_lock` when `HAVE_DD_LOCK` is enabled.

## Integration Points
Pairs with `telldir.c`; public callers pass cookies from `telldir`, while `_seekdir` manipulates `DIR` internals.

## Risks
Invalid cookies are silently ignored by `_seekdir`. Correct locking depends on both files agreeing about `HAVE_DD_LOCK` and on `_seekdir` not being used without the public wrapper when external synchronization is required.

## Test/Build Signals
Compiled only under `!HAVE_OPENDIR`. Tests should create cookies with `telldir`, seek forward and rewind to zero, and verify behavior with stale or single-use cookies.
