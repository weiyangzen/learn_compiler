# Research: sources/rust/library/alloc/src/vec/into_iter.rs

## Purpose

`vec/into_iter.rs` implements `Vec<T, A>`'s owning iterator, `IntoIter<T, A>`. It moves elements out of a vector, owns and eventually frees the original allocation, supports double-ended iteration, exposes remaining slices, and participates in in-place collection specialization.

## Important APIs/Data Structures

- `IntoIter<T, A>` stores the allocation start `buf`, capacity `cap`, allocator in `ManuallyDrop<A>`, current read pointer `ptr`, and logical end pointer `end`.
- For ZSTs, `end` encodes length as a byte offset from `ptr`; for non-ZSTs it is an actual element-end pointer.
- `as_slice`, `as_mut_slice`, `AsRef<[T]>`, and `Debug` expose remaining elements.
- `forget_allocation_drop_remaining`, `forget_remaining_elements`, and `forget_remaining_elements_and_dealloc` support in-place collection and optimized exhaustion.
- Iterator impls include `next`, `advance_by`, `next_chunk`, `fold`, `try_fold`, `DoubleEndedIterator`, `ExactSizeIterator`, `TrustedLen`, `TrustedFused`, and `TrustedRandomAccessNoCoerce` for `NonDrop` items.
- `Drop` destroys remaining elements and deallocates through `RawVec`.
- `InPlaceIterable`, `SourceIter`, and `AsVecIntoIter` impls expose this iterator to in-place vector collection.

## Control Flow

`next` checks whether `ptr` has reached `end`. For ZSTs it decreases the encoded length in `end` while reading from the aligned dangling/current pointer. For non-ZSTs it reads from `ptr`, advances `ptr`, and returns the moved value. `next_back` mirrors this by moving `end` backward for non-ZSTs and using length encoding for ZSTs.

Bulk operations (`advance_by`, `advance_back_by`, `fold`, `try_fold`, `next_chunk`) update pointers before running user code or dropping moved elements where needed, preventing double-drop if user code panics. `fold` consumes the iterator completely and then deallocates without a redundant remaining-elements drop.

`Drop` installs a guard whose destructor frees the allocation; it then drops the remaining raw slice. This ordering ensures allocation deallocation still happens if element destructors panic.

The in-place collection hooks let `vec/in_place_collect.rs` get mutable access to the backing `IntoIter`, reuse the allocation, and suppress normal allocation ownership when the allocation is transferred to a new `Vec`.

## Dependencies

- `crate::raw_vec::RawVec` handles allocation deallocation and empty dangling pointers.
- `crate::alloc::{Allocator, Global}` and `ManuallyDrop<A>` manage allocator ownership.
- `core::iter` marker traits, `core::ptr`, `NonNull`, `MaybeUninit`, `array::IntoIter`, `SizedTypeProperties`, and `NonZero` support raw iteration and optimized adapters.
- `VecDeque` conversion is available under `not(no_global_oom_handling)`.
- `super::AsVecIntoIter` connects this type to in-place collection.

## Integration Points

- Produced by `Vec::into_iter` and consumed by normal iterator APIs.
- `into_vecdeque` transfers the contiguous remaining range into `VecDeque` without moving individual elements.
- `Clone for IntoIter` clones the remaining slice into a new vector when `T: Clone`.
- `TrustedRandomAccessNoCoerce` makes optimized collection possible for copy-like `NonDrop` types.
- `InPlaceIterable` and `SourceIter` are fundamental to allocation-recycling `collect::<Vec<_>>()`.

## Risks

- ZST length encoding depends on mutating `end` rather than `ptr` so `ptr` remains aligned; treating `end` as an aligned element pointer in ZST paths would be unsound.
- `alloc` is manually dropped exactly once through `dealloc_only`; misuse of `ManuallyDrop::take` can double-free or leak allocator state.
- Pointer updates must occur before calls that can panic to avoid dropping already yielded elements.
- Trusted random access intentionally does not advance `ptr`; it is only sound for `NonDrop` items because the normal drop path would otherwise still believe elements remain.

## Test/Build Signals

- Doctests cover remaining slices, mutable remaining slices, defaults, conversion examples, and leak-prevention snippets for Miri.
- Marker trait impls (`TrustedLen`, `TrustedFused`, `TrustedRandomAccessNoCoerce`, `InPlaceIterable`) are compile-time signals for optimizer-sensitive behavior.
- Important tests should include ZST and non-ZST iteration, double-ended mixing, partial drops, panicking destructors, `next_chunk`, `advance_by`, clone, `into_vecdeque`, custom allocators, and in-place collection reuse.
