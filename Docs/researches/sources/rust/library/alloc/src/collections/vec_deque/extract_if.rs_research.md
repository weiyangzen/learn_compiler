# Research: sources/rust/library/alloc/src/collections/vec_deque/extract_if.rs

## Purpose

`vec_deque/extract_if.rs` implements the unstable `VecDeque::extract_if` iterator. It scans a bounded logical range, lets a predicate mutate each visited element, removes and yields elements for which the predicate returns `true`, and compacts retained elements in place.

## Important APIs and Data Structures

- `ExtractIf<'a, T, F, A = Global>` stores a mutable deque reference, current logical `idx`, exclusive `end`, deletion count `del`, original `old_len`, and predicate `pred`.
- `new` accepts a `RangeBounds<usize>`, normalizes it with `slice::range`, records the original length, and temporarily sets `vec.len = 0` to guard against leak amplification.
- `allocator` exposes the underlying allocator for allocator API users.
- `Iterator::next` performs predicate-driven removal and compaction.
- `Drop` shifts unchecked trailing elements down and restores the final length.

## Control Flow

Construction computes the scan range within the original length and hides all elements by setting the deque length to zero. This prevents leaked iterators from leaving a deque that still claims ownership of a partially processed buffer.

Each `next` loop visits logical indices from `idx` to `end`. It converts the logical index to a wrapped physical buffer slot, forms a mutable reference by pointer arithmetic because `len` is zero, runs the predicate, and only then increments `idx` so panic leaves the current element recoverable.

When the predicate returns true, `del` increments and the element is read out of the buffer for yielding. When it returns false after earlier deletions, the current retained element is moved down to the earliest hole using `wrap_copy`.

On drop, if anything was deleted, all remaining unvisited tail elements from `idx..old_len` are moved down by `del` positions. The deque length is restored to `old_len - del`.

## Dependencies

The file depends on `core::ops::{Range, RangeBounds}`, `core::{fmt, ptr, slice}`, `super::VecDeque`, and `crate::alloc::{Allocator, Global}`. It relies on internal `VecDeque` methods `len`, `to_wrapped_index`, `ptr`, `wrap_copy`, and `allocator`.

## Integration Points

`ExtractIf` is created by `VecDeque::extract_if` and operates directly on the deque's ring-buffer storage. Its behavior parallels `retain_mut` for retained elements and `drain` for removed elements, but with predicate-controlled removal and a user-selected range.

`fmt::Debug` peeks at the next unvisited element without relying on normal indexing, because the deque length is intentionally zero during iteration.

## Risks

The length-zero strategy is correct only if every access uses the saved `old_len`, range bounds, and pointer methods carefully. A bad index update can leak or double-drop elements, especially if the predicate panics.

Compaction across a wrapped ring buffer depends on `wrap_copy` handling overlap and wrap boundaries. Deleting only inside a subrange while retaining elements before and after that range requires correct `idx`, `end`, and tail movement accounting.

The iterator is lazy; dropping it early must retain all unvisited elements and only remove yielded ones.

## Test and Build Signals

Relevant tests should cover empty ranges, full ranges, partial ranges, all-true/all-false predicates, alternating removals, wrapped buffers, early drop, panic in predicate, ZSTs, and allocator-generic builds. `Debug` output should be safe while the deque length is zero.
