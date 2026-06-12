# Research: sources/valgrind/drd/drd_segment.h

## Purpose
`drd_segment.h` defines the segment data structure and public segment-management API used throughout DRD's race detector.

## Important APIs/Data Structures
`Segment` stores global links, per-thread links, owning `DrdThreadId`, reference count, `ExeContext` stack trace, `VectorClock`, and a `struct bitmap` for memory accesses. Inline helpers expose reference count and bitmap access. Public declarations cover creation, retain/release, merge, print, trace, and statistics.

## Control Flow
Clients create segments with `DRD_(sg_new)`, attach them to per-thread lists elsewhere, retain them when synchronization objects need a durable happens-before source, and release them with `DRD_(sg_put)`. Bitmap access usually flows through `DRD_(sg_bm)`.

## Dependencies
The header depends on `drd_vc.h`, `pub_drd_bitmap.h`, and Valgrind execution-context/stacktrace types.

## Integration Points
`drd_thread.c` owns most segment-list manipulation. Mutex, rwlock, and semaphore modules store segment references to model future synchronization. Instrumentation records loads and stores into the current segment bitmap through `drd_thread_bitmap.h`.

## Risks
The struct is shared across many modules, so field layout changes are high impact. Inline helpers rely on optional consistency assertions and otherwise trust callers to pass live segment pointers.

## Test/Build Signals
Build breaks quickly if vector-clock or bitmap definitions are unavailable. Runtime checks should cover segment creation, deletion via reference count, bitmap recording, and merging under synchronization-heavy workloads.
