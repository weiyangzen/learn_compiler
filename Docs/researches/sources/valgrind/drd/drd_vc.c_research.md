# Research: sources/valgrind/drd/drd_vc.c

## Purpose
`drd_vc.c` implements DRD vector clocks: sorted thread-id/counter arrays used to represent happens-before ordering between segments.

## Important APIs/Data Structures
The implementation operates on `VectorClock`, whose elements are `VCElem { threadid, count }`. Public functions include initialization/cleanup, copy/assign, increment, ordering, min, combine, print, allocated-string print, invariant check, and a test entry point declared in the header.

## Control Flow
`vc_init` reserves storage and optionally copies initial elements. `vc_increment` updates an existing thread counter or creates a single-element clock and combines it. `vc_combine` computes an elementwise maximum while preserving sorted thread IDs and expanding capacity if needed. `vc_min` computes elementwise minimum and clears entries missing from the other clock to zero. `vc_reserve` chooses between the embedded preallocated array and heap allocation.

## Dependencies
The file depends on Valgrind basics, assertions, libc helpers, printing, and malloc/free. It is otherwise self-contained and used by segments and thread/synchronization modules.

## Integration Points
`drd_segment.c` initializes segment vector clocks. `drd_thread.c`, mutexes, rwlocks, and semaphores combine vector clocks to model synchronization. Race detection relies on `vc_lte`/`vc_ordered` semantics from this module.

## Risks
The representation invariant requires sorted unique thread IDs; callers passing unsorted initial arrays to `vc_init` can violate assumptions. `vc_min` leaves zero-count entries instead of removing them, which is intentional in this implementation but important for comparisons and printing. Counter overflow is asserted.

## Test/Build Signals
Tests should verify combine/min/lte/order behavior with disjoint and overlapping thread sets, capacity growth beyond `VC_PREALLOCATED`, cleanup back to empty, and counter increments. Build signals are mostly Valgrind allocator and assertion macro compatibility.
