# Research: sources/rust/library/alloctests/tests/collections/binary_heap.rs

## Purpose
Exercises `BinaryHeap` behavior across iteration, sorted consuming/draining, exact-size and trusted-length iterators, peek mutation, push/pop, append, retain, panic safety, leaks, and covariance.

## Important APIs/Data Structures
Uses `alloc::collections::binary_heap::*`, `Box`, `TrustedLen`, `mem`, `catch_unwind`, `AssertUnwindSafe`, and `CrashTestDummy`/`Panic`. Important methods include `iter`, `into_iter`, `into_iter_sorted`, `drain`, `drain_sorted`, `peek`, `peek_mut`, `pop`, `pop_if`, `push`, `append`, `extend`, and `retain`.

## Control Flow
Tests build heaps from known vectors, perform operations, and assert heap order, length, iterator hints, and resulting vectors. Panic tests wrap heap operations in `catch_unwind` and inspect drop counts. Leak/forget tests intentionally forget guards or drains to verify remaining heap state and no double-drop behavior.

## Dependencies
Depends on binary heap internals exposed through alloc, `TrustedLen`, panic unwinding, and shared crash-test helpers.

## Integration Points
This is the main semantic test surface for `BinaryHeap` in the listed collection subset. It validates both public API behavior and internal iterator trait contracts used by alloc collections.

## Risks
Tests involving `mem::forget`, leaked `PeekMut`, and panic paths are sensitive to destructor order and panic strategy. Sorted output expectations must respect max-heap semantics. Some APIs are nightly-only.

## Test/Build Signals
Assertions verify order, lengths, size hints, drop counts, and panic recovery. Tests requiring unwinding are ignored when `panic != unwind`. Build requires binary heap feature gates from the test root.
