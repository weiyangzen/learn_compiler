# Research: sources/valgrind/drd/drd_thread.h

## Purpose
`drd_thread.h` declares DRD's thread identity, thread-state, segment, conflict-set, and memory-recording interfaces.

## Important APIs/Data Structures
The header defines `DRD_N_THREADS`, `DRD_INVALID_THREADID`, `INVALID_POSIX_THREADID`, `PThreadId`, and `ThreadInfo`. It exposes global current-thread/conflict-set variables and declarations for lifecycle, ID conversion, stack tracking, pthread create/join/cancel handling, synchronization nesting, segment/vector-clock operations, conflict-set updates, race reporting, and statistics. Inline helpers validate thread IDs, fetch the running thread, fetch the conflict set, test recording flags, update stack minima, and fetch current segments.

## Control Flow
Callers initialize thread state, create DRD IDs around Valgrind thread creation, set POSIX IDs from intercepts, update running thread on scheduling changes, create/merge/combine segments on synchronization, and query recording flags before instrumenting memory accesses.

## Dependencies
The header includes `drd_basics.h`, `drd_segment.h`, `pub_drd_bitmap.h`, Valgrind assertions, stacktrace, and thread-state definitions.

## Integration Points
This is one of DRD's central headers: synchronization modules, allocation cleanup, instrumentation helpers, error reporting, and pthread intercept request handling all depend on it.

## Risks
The inline helpers access global arrays directly, so initialization order and current-thread synchronization are critical. `ThreadInfo` is broad shared state; adding fields or changing semantics can affect lifecycle, race detection, and platform-specific code.

## Test/Build Signals
Compilation catches many integration issues because this header is broadly included. Runtime tests should verify current-thread tracking, recording suppression during synchronization nesting, stack address predicates, and segment access from instrumentation.
