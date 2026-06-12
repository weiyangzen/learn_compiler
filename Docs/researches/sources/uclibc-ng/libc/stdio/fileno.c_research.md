# Research: sources/uclibc-ng/libc/stdio/fileno.c

## Purpose
Implements `fileno` and `fileno_unlocked`, exposing the fd behind normal streams.

## Important APIs/Data Structures
`fileno_unlocked(FILE *stream)` returns `stream->__filedes` for non-custom streams with nonnegative fds, otherwise sets `EBADF`; locked `fileno` wraps it in thread builds.

## Control Flow
Validation precedes a simple custom-stream/fd check; errors do not mutate stream state.

## Dependencies
Depends on `_stdio.h` and custom stream markers.

## Integration Points
Used by applications and internal code needing an OS file descriptor, while rejecting cookie streams.

## Risks
Custom streams intentionally have no fd; callers assuming every stream maps to an fd get `EBADF`.

## Test/Build Signals
Tests should cover normal files, stdin/stdout, closed streams, custom streams, and locked/unlocked variants.
