# Research: sources/rust/library/alloc/src/collections/binary_heap/mod.rs

## Purpose

This file implements `BinaryHeap`, the standard max-heap priority queue backed by `Vec<T, A>`. It provides construction, mutation, capacity management, heap-order algorithms, sorted and unsorted iteration/draining, allocator support, conversion traits, and panic/leak-aware guards.

## Important APIs/data structures

- `BinaryHeap<T, A = Global>` stores all elements in `data: Vec<T, A>` using the usual array heap invariant.
- `PeekMut<'a, T, A>` is a mutable guard for the max element; it can refresh, pop, or restore heap order on drop.
- `RebuildOnDrop` rebuilds a possibly disturbed heap tail after retain/extend even when user code panics.
- `Hole<'a, T>` temporarily removes one vector slot during sift operations and writes the element back on drop.
- Public constructors include `new`, `with_capacity`, `new_in`, `with_capacity_in`, and unsafe `from_raw_vec`.
- Core heap APIs include `peek`, `peek_mut`, `push`, `pop`, unstable `pop_if`, `append`, `retain`, `into_sorted_vec`, `as_slice`, unstable unsafe `as_mut_slice`, and `into_vec`.
- Iterator types include `Iter`, `IntoIter`, unstable `IntoIterSorted`, `Drain`, and unstable `DrainSorted`.
- Conversion traits cover `From<Vec<T, A>>`, `From<[T; N]>`, `From<BinaryHeap<T, A>> for Vec<T, A>`, `FromIterator`, `IntoIterator`, and `Extend`.

## Control flow

`push` appends to the vector and `sift_up`s from the new index. `pop` removes the final element, swaps it with the root when needed, and `sift_down_to_bottom`s the replacement. `into_sorted_vec` repeatedly swaps the root to the end and restores heap order over the shrinking prefix, yielding ascending order. `rebuild` heapifies bottom-up from `len / 2`; `rebuild_tail` chooses between full heapify and repeated `sift_up` based on tail size. `append`, `retain`, and `extend` mutate the backing vector first and then rebuild the affected region. Sorted iterators/drains repeatedly call `pop`; unsorted iterators delegate to the vector.

## Dependencies

The implementation depends on `core::alloc::Allocator`, iterator marker traits (`FusedIterator`, `TrustedLen`, `TrustedFused`, `SourceIter`, `InPlaceIterable`), `core::mem`, `core::ptr`, `NonZero`, `Deref`, `DerefMut`, `fmt`, `crate::vec::Vec`, `crate::slice`, `crate::alloc::Global`, and `crate::collections::TryReserveError`. It conditionally integrates with `crate::vec::AsVecIntoIter` outside tests.

## Integration points

`BinaryHeap` is exported as a standard collection and participates in normal collection traits, allocator APIs, in-place iteration optimizations, and diagnostics through `rustc_diagnostic_item` attributes. It underpins priority queue use cases and exposes both heap-order and arbitrary-order traversal depending on API choice.

## Risks

Unsafe heap sifting depends on `Hole` always restoring the moved element and never reading the current hole. `PeekMut` uses leak amplification by temporarily setting vector length to one; leaks are allowed to leak elements but must leave the remaining heap valid. Unsafe `from_raw_vec` and `as_mut_slice` push heap-invariant responsibility to callers. `DrainSorted` drop must remove remaining elements safely even if item drops panic. Existing FIXME comments note possible child-index overflow for ZST-heavy cases.

## Test/build signals

The file is heavily documented with examples and stability attributes. Useful tests include heap invariant checks after every mutator, `PeekMut` mutation/refresh/pop/leak behavior, panic during retain/extend/drop, capacity reservation errors, allocator API behavior, sorted output order, `DrainSorted` drop semantics, and trait coherence for iterator types. No standalone tests were run for this report.
