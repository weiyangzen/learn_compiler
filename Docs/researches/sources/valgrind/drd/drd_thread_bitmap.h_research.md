# Research: sources/valgrind/drd/drd_thread_bitmap.h

## Purpose
`drd_thread_bitmap.h` provides inline fast-path helpers that record the running thread's memory accesses into the current segment bitmap and immediately test whether the access conflicts with the current conflict set.

## Important APIs/Data Structures
The header defines inline functions for load and store sizes 1, 2, 4, 8, plus arbitrary ranges. They operate on `DRD_(sg_bm)(DRD_(running_thread_get_segment)())` and compare against `DRD_(thread_get_conflict_set)()`.

## Control Flow
Each helper first records the access into the running segment's bitmap, then performs a conflict query on the conflict-set bitmap. Aligned 2/4/8-byte operations use specialized bitmap APIs; unaligned operations fall back to range marking and range conflict checks. Partially aligned 8-byte accesses split into two aligned 4-byte accesses.

## Dependencies
The header depends on `drd_bitmap.h`, `drd_thread.h`, and `pub_drd_bitmap.h`, especially the inline current-thread and segment helpers.

## Integration Points
Instrumentation-generated load/store handlers should call these helpers to maintain segment access history and detect races. They rely on `drd_thread.c` keeping the current conflict set up to date on context switches and synchronization events.

## Risks
Because these functions are inline and on the hot path, any change can affect performance and generated instrumentation behavior. They assume the running thread and current segment are valid and that synchronization nesting has already been considered before instrumentation calls them.

## Test/Build Signals
Build signals include availability of specialized bitmap primitives. Runtime tests should cover aligned and unaligned load/store accesses, arbitrary ranges, and conflict detection against prior unordered segments.
