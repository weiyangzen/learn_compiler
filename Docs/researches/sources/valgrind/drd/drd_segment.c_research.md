# Research: sources/valgrind/drd/drd_segment.c

## Purpose
`drd_segment.c` implements DRD's segment object: a contiguous sequence of operations in one thread with an associated vector clock and memory-access bitmap. Segments are the unit used to determine whether memory accesses are ordered or can race.

## Important APIs/Data Structures
The global `DRD_(g_sg_list)` links all live segments. `Segment` contains global and per-thread list links, owner `tid`, reference count, starting stack trace, `VectorClock`, and bitmap. Public functions allocate, retain, release, merge, print, trace, and report segment counters.

## Control Flow
`DRD_(sg_new)` allocates a segment, initializes it from the creator's latest vector clock when available, increments the created thread's vector-clock component, initializes the bitmap, and inserts the segment into the global list. `DRD_(sg_get)` and `DRD_(sg_put)` manage reference counts; when the count reaches zero, `sg_delete` unlinks and frees the segment. `DRD_(sg_merge)` keeps the first segment's vector clock and stack trace while merging the second bitmap into it.

## Dependencies
The file depends on `drd_vc`, `pub_drd_bitmap`, `drd_thread`, and Valgrind execution-context, stack pointer, malloc/free, and messaging APIs.

## Integration Points
Thread state owns per-thread segment lists, synchronization objects retain references to latest unlock/post segments, and race reporting prints segment stack traces. Memory lifetime cleanup iterates `DRD_(g_sg_list)` to clear stale bitmap ranges.

## Risks
Reference-count correctness is critical because mutexes, rwlocks, semaphores, and thread lists all share segment pointers. `sg_merge` requires both segments to have `refcnt == 1`, so any retained synchronization segment prevents merging. Initial vector-clock copying assumes thread-creation synchronization keeps the creator alive until the copy is complete.

## Test/Build Signals
Good runtime signals include stable segment alive/created/merge counters, no leaks after thread deletion, and consistent race reports after segment merging. Build requires bitmap and vector-clock APIs to match the embedded `Segment` fields.
