# Research: sources/rust/library/alloc/src/vec/spec_from_iter.rs

## Purpose

`spec_from_iter.rs` is the first specialization layer for `Vec::from_iter`. It routes generic iterators to nested specialization and optimizes collection from an existing vector `IntoIter` by reusing the original allocation when profitable.

## Important APIs/Data Structures

- `SpecFromIter<T, I>` defines `from_iter(iter: I) -> Self`.
- The generic iterator impl delegates to `SpecFromIterNested::from_iter`.
- The `IntoIter<T>` impl can rebuild a `Vec` from the iterator's buffer, pointer, length, and capacity.

## Control Flow

For generic iterators, control passes to the nested layer that chooses ordinary or `TrustedLen` collection. For `IntoIter<T>`, the code checks whether the iterator has advanced. If it has not advanced, or the remaining length is at least half the capacity, it wraps the iterator in `ManuallyDrop`, optionally moves remaining elements to the front with `ptr::copy`, and returns `Vec::from_parts`. Otherwise it falls back to a fresh vector and `spec_extend`.

## Dependencies

The file uses `core::mem::ManuallyDrop`, `core::ptr`, `super::{IntoIter, SpecExtend, SpecFromIterNested, Vec}`.

## Integration Points

`mod.rs` uses `SpecFromIter` in the `FromIterator<T> for Vec<T>` impl. The specialization integrates tightly with `IntoIter` internals and with `Vec::from_parts` ownership reconstruction.

## Risks

The allocation-reuse path must preserve allocation provenance, move only initialized remaining elements, and avoid dropping the original iterator after reconstructing the vector. The half-capacity heuristic is a performance/space tradeoff and should not become a semantic guarantee.

## Test/Build Signals

Signals include collecting an unadvanced vector iterator, a partially advanced iterator, and a heavily advanced iterator; drop tests for elements before and after the iterator cursor; and capacity behavior tests that avoid relying on unspecified allocation details.
