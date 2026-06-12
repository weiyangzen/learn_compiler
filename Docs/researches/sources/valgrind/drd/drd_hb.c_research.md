# Research: sources/valgrind/drd/drd_hb.c

## Purpose
`drd_hb.c` implements user-defined happens-before annotations. It lets client code associate ordering with an arbitrary address that is not a pthread synchronization object.

## Important APIs/Data Structures
Public functions include `DRD_(hb_set_trace)`, `DRD_(hb_get)`, `DRD_(hb_get_or_allocate)`, `DRD_(hb_happens_before)`, `DRD_(hb_happens_after)`, and `DRD_(hb_happens_done)`. The shared object state is `struct hb_info` from `drd_clientobj.h`, and the local `struct hb_thread_info` stores a DRD thread ID and the segment captured at the most recent happens-before annotation.

## Control Flow
`hb_get_or_allocate()` creates a `ClientHbvar` unless another client object already occupies the address. `hb_happens_before()` stores the current thread's latest segment for the annotation address, then starts a new segment. `hb_happens_after()` starts a new segment for the current thread, combines vector clocks from other threads' saved segments, and updates the conflict set. `hb_happens_done()` removes the annotation object or reports a missing annotation.

## Dependencies
The file depends on the client-object registry, error reporting, Valgrind OSet allocation, current-thread/IP helpers, segment references, vector-clock operations, and thread conflict-set updates.

## Integration Points
`drd.h` exposes `ANNOTATE_HAPPENS_BEFORE` and `ANNOTATE_HAPPENS_AFTER`, and `drd_clientreq.c` dispatches those public requests here. `drd_main.c` toggles tracing through `--trace-hb`. `drd_clientobj.c` removes hb objects and calls cleanup.

## Risks
The annotation address must not overlap another modeled synchronization object. Segment references must be released in cleanup. Happens-after before any useful happens-before for another thread produces no ordering; `hb_happens_done()` reports only if the object is missing.

## Test/Build Signals
Tests should verify that annotated producer/consumer code no longer reports races, that wrong-type addresses produce generic errors, and that `--trace-hb=yes` logs happens-before/after/done events.
