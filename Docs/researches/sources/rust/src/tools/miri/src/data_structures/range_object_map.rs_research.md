# Research: sources/rust/src/tools/miri/src/data_structures/range_object_map.rs

## Purpose
This file implements a sorted map from allocation ranges to discrete, non-splittable objects. Unlike `DedupRangeMap`, ranges are not divided on access; callers classify access overlap and explicitly insert or remove whole objects.

## Important APIs and Data Structures
- `Elem<T>` stores an `AllocRange` and associated data.
- `RangeObjectMap<T>` stores sorted, non-overlapping elements in a `Vec`.
- `AccessType` classifies a requested range as `PerfectlyOverlapping`, `Empty`, or `ImperfectlyOverlapping`.
- `access_type` determines how a range relates to existing objects.
- `insert_at_pos`, `remove_pos_range`, `remove_from_pos`, and `iter` mutate or inspect objects.
- `Index` and `IndexMut` allow access by previously returned position.

## Control Flow
`find_offset` binary-searches for the object containing an offset or the insertion position for that offset. `access_type` checks whether the start and end of an access fall inside existing objects and returns the exact overlap class. Perfect overlap requires identical start and size. Empty access returns the insertion position when no object is touched. Imperfect overlap returns a position range covering all touched objects. Insertion takes a caller-supplied position and asserts non-overlap with neighbors.

## Dependencies
The file depends on `rustc_abi::Size`, `rustc_const_eval::interpret::AllocRange`, standard ranges, and indexing traits. It is used by weak-memory emulation to track atomic store buffers by allocation subrange.

## Integration Points
`StoreBufferAlloc` in `weak_memory.rs` uses `RangeObjectMap<StoreBuffer>` to distinguish perfectly overlapping atomic accesses from mixed-size or non-atomic overlapping accesses. The position-returning API avoids repeating binary searches after `access_type`.

## Risks
The code assumes ranges are non-empty; `access_type` subtracts one byte from `range.end()` to test the inclusive last byte. Passing an empty range would underflow or misclassify. Correct insertion requires callers to use positions returned by the current map state; stale positions can panic or violate expectations. Imperfect overlap intentionally removes or rejects whole objects, so callers must have already validated whether that is semantically allowed.

## Test and Build Signals
The file contains unit tests for empty maps, overlapping insert panic, boundary handling, perfect overlap, and straddling overlaps across one or more objects. Integration tests in weak-memory mixed-size and mixed-atomicity behavior are important consumers.
