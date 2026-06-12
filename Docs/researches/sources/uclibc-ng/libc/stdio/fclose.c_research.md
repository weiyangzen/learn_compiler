# Research: sources/uclibc-ng/libc/stdio/fclose.c

## Purpose
Implements `fclose`, flushing, closing, unlinking/freeing stream resources, and marking streams closed.

## Important APIs/Data Structures
`fclose(FILE *stream) returns 0 or EOF; it uses open-list locks`, `fflush_unlocked`, `__CLOSE`, buffer/free macros, and deferred free counters under threaded buffered builds.

## Control Flow
It removes or marks the stream in the open list, locks the stream, validates, flushes pending output, closes the backend even if flush failed, marks the stream disabled, unlocks, frees owned buffers/files, and returns error status.

## Dependencies
Depends on `_stdio.h`, `fflush_unlocked`, custom close hooks, open-list state, and thread/buffer configuration.

## Integration Points
Central cleanup path for all normal and custom streams; interacts tightly with `fflush.c` open-list traversal.

## Risks
Concurrency and ownership are high risk: double close, close during open-list iteration, and freeing static standard streams must be avoided.

## Test/Build Signals
Tests should close normal files, custom streams, write-error streams, already flushed streams, and concurrent `fflush(NULL)`/close scenarios.
