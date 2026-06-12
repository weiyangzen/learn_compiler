# Research: sources/rust/library/alloc/src/vec/drain.rs

## Purpose

`vec/drain.rs` implements `std::vec::Drain`, the iterator produced by `Vec::drain`. It moves selected elements out of a vector while preserving the original allocation and restoring the undrained tail when the iterator is dropped or explicitly kept.

## Important APIs/Data Structures

- `Drain<'a, T, A>` stores `tail_start`, `tail_len`, a `slice::Iter<'a, T>` over the drained range, and `NonNull<Vec<T, A>>` for the source vector.
- `as_slice` and `AsRef<[T]>` expose the remaining unyielded drained elements.
- `allocator` returns the source vector allocator under the unstable allocator API.
- `keep_rest` preserves unyielded drained elements instead of dropping them.
- Iterator impls provide `next`, `next_back`, `size_hint`, `ExactSizeIterator`, `TrustedLen`, and `FusedIterator`.
- `Drop` finalizes the drain by dropping unyielded removed elements and moving the tail into place.

## Control Flow

`next` and `next_back` read elements out of the iterator range with `ptr::read`, transferring ownership to the caller. The source vector length has already been shortened by `Vec::drain`, so these reads avoid double-drop through the vector.

`keep_rest` suppresses `Drop` with `ManuallyDrop`, moves any unyielded drained elements back to the current vector end, moves the untouched tail after them, and sets the final vector length. For zero-sized types, only length arithmetic is needed.

`Drop` first installs a guard that will move the tail back even if element dropping panics. For zero-sized types it restores length and truncates to drop the correct count. For non-ZSTs it drops the remaining drained slice in place using a mutable-provenance pointer reconstructed from the original vector allocation.

## Dependencies

- `super::Vec` for source storage and length/allocator operations.
- `crate::alloc::{Allocator, Global}` for allocator-parameterized vectors.
- `core::slice::Iter`, `ptr`, `mem::ManuallyDrop`, `SizedTypeProperties`, `NonNull`, and iterator marker traits.

## Integration Points

- Created by `Vec::drain` in `vec/mod.rs`; this file owns the iterator behavior after construction.
- `vec::Splice` touches `Drain` internals, which is why `Drop` avoids calling `as_slice()` when `iter.len() == 0` and documents dangling-pointer concerns.
- `keep_rest` is an unstable extension point for preserving remaining elements after partial iteration.

## Risks

- The source vector length, tail position, and iterator range must stay consistent or the drop path can leak, double-drop, or copy overlapping memory incorrectly.
- Panic during dropping an element is handled by a tail-moving guard; changes must preserve that guard ordering.
- ZSTs use length-only semantics and cannot be treated as address-identifiable elements.
- Raw pointer provenance matters in `Drop`; the implementation reconstructs a mutable pointer from the source vector rather than using the shared slice iterator pointer directly.

## Test/Build Signals

- The file has doctest examples for `Drain`, `as_slice`, and `keep_rest`, but no local unit tests.
- Trait impls assert API surface through stable markers: `DoubleEndedIterator`, `ExactSizeIterator`, `TrustedLen`, and `FusedIterator`.
- Useful tests should cover full drain, partial drain, `next_back`, `keep_rest`, ZST drains, panicking destructors, and allocator-aware vectors.
