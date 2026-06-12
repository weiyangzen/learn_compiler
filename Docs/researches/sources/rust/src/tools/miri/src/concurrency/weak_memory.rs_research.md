# Research: sources/rust/src/tools/miri/src/concurrency/weak_memory.rs

## Purpose
This file implements Miri's C++11/C++20-inspired weak-memory emulation for atomic accesses using per-allocation, per-range store buffers. It allows atomic loads to read older valid stores while remaining constrained by vector-clock, modification-order, SeqCst, and data-race rules.

## Important APIs and Data Structures
- `StoreBufferAlloc` stores a `RangeObjectMap<StoreBuffer>` behind a `RefCell` for atomic objects in one allocation.
- `StoreBuffer` is a modification-order `VecDeque<StoreElement>` with a fixed limit of 128 entries.
- `StoreElement` records store thread index, store timestamp, synchronization clock, SeqCst marking, optional scalar value, and `LoadInfo`.
- `LoadInfo` records first load timestamps per thread and whether an SC load observed the store.
- `LoadRecency` reports whether a load read the latest or an outdated value.
- Extension methods include `buffered_atomic_read`, `buffered_atomic_write`, `buffered_atomic_rmw`, and `perform_read_on_buffered_latest`.

## Control Flow
Atomic writes call into data-race validation first, compute a sync clock, create or reuse a perfectly overlapping store buffer, and append a store element. RMWs perform SeqCst bookkeeping when needed, read from the latest store, and append the new value. Atomic reads look up a matching store buffer; if present, they randomly choose a valid store candidate according to happens-before, modification-order, load-info, and SeqCst constraints, then validate the load against the selected element's sync clock and record load metadata. If no buffer exists or weak memory is disabled, reads fall back to the latest in-memory value.

Non-atomic writes remove perfectly or imperfectly overlapping store buffers when prior accesses are synchronized, so future atomic behavior starts from the actual memory value. Store buffers are lazily created on first atomic write and destroyed on non-atomic or mismatched overlapping writes.

## Dependencies
The implementation depends on the vector-clock data-race backend, `ThreadClockSet`, `GlobalDataRaceHandler`, `AllocDataRaceHandler`, `RangeObjectMap`, `AllocRange`, `Scalar`, and Miri's RNG. It relies on data-race validation to reject unsynchronized mixed atomicity or mixed-size cases before buffer replacement.

## Integration Points
Atomic memory operation implementations call these helpers after validation and ordinary memory updates. Diagnostics integrate through `NonHaltingDiagnostic::WeakMemoryOutdatedLoad` when outdated-load tracking is enabled. GC/provenance traversal visits scalar values stored in buffered writes. `RangeObjectMap` provides the object-overlap model needed for lazy atomic-object creation and deletion.

## Risks
The model is intentionally incomplete: comments document that it may miss legal weak behaviors and is not fully C++20-correct for all SC/fence cases. The bounded store buffer can drop older behaviors. Only scalar values are represented, and partial initialization is a FIXME. Random candidate selection makes behavior seed-dependent. Correctness relies on data-race checks running before buffer mutation; using these helpers out of order can accept invalid mixed-size or mixed-atomicity behavior.

## Test and Build Signals
Relevant tests are Miri weak-memory suites, especially outdated loads, SeqCst ordering, RMWs, fences, mixed atomic/non-atomic access, mixed-size atomic access, and store-buffer truncation boundaries. Enabling `track_outdated_loads` should produce diagnostics when a stale value is selected.
