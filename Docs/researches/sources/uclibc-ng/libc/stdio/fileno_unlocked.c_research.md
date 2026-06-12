# Research: sources/uclibc-ng/libc/stdio/fileno_unlocked.c

## Purpose
Selector file that builds `fileno_unlocked` from `fileno.c`. It emits the unlocked file-descriptor query in a separate translation unit while sharing the implementation and error semantics with the locked wrapper.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `fileno.c`. The selected API is `fileno_unlocked(FILE *stream)`, which inspects the private `FILE->__filedes` field and rejects custom streams or negative descriptors with `EBADF`.

## Control Flow
Runtime behavior is the unlocked branch from `fileno.c`: validate the stream, check that it is not a custom cookie stream and has a nonnegative fd, return that fd, otherwise set `errno` to `EBADF` and return `-1`. No stream mutex is acquired.

## Dependencies
Depends on `fileno.c` and `_stdio.h` for stream validation, custom-stream detection, and access to the private file descriptor field. It also depends on the build split keeping `__DO_UNLOCKED` local to this object.

## Integration Points
Provides the public unlocked fd query used by callers that manage synchronization themselves. It also aligns with `fopencookie.c`, whose custom streams intentionally fail descriptor queries.

## Risks
Build selection errors affect symbol availability. Runtime risk is mostly semantic: cookie streams do not expose fds, and closed or concurrently closing streams can yield `EBADF` or stale observations without caller locking.

## Test/Build Signals
Build should export `fileno_unlocked` once. Runtime tests should query normal file streams, standard streams, custom streams, closed streams, and compare behavior with locked `fileno` in threaded builds.
