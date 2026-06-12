# Research: sources/uclibc-ng/include/stdio_ext.h

## Purpose

`stdio_ext.h` exposes Solaris/glibc-style helpers for querying and controlling uClibc-ng `FILE` stream internals.

## Important APIs and Data Structures

It defines locking-mode enum values `FSETLOCKING_QUERY`, `FSETLOCKING_INTERNAL`, `and FSETLOCKING_BYCALLER. APIs include __fbufsize`, `__freading`, `__fwriting`, `__freadable`, `__fwritable`, `__flbf`, `__fpurge`, `__fpending`, `_flushlbf`, `and __fsetlocking`.

## Control Flow

There is no header runtime logic. Callers query stream state, purge buffers, flush line-buffered streams, or change whether stdio performs internal locking.

## Dependencies

The dependency is `<stdio.h>` for `FILE` and `size_t`.

## Integration Points

It integrates with programs that need glibc-compatible stdio extensions, buffering diagnostics, and performance-sensitive code managing stream locks manually.

## Risks

Risks include reliance on nonstandard FILE internals, undefined behavior if callers mix BYCALLER locking with unsafe concurrent access, and portability issues on non-glibc/uClibc systems.

## Test and Build Signals

Signals include compiling extension users and runtime tests against temporary streams for pending bytes, purge behavior, and lock-mode return values.
