# Research: sources/rust/library/alloc/src/collections/vec_deque/iter.rs

## Purpose

`vec_deque/iter.rs` implements `VecDeque::Iter`, the immutable borrowing iterator over a deque's elements. It presents logical deque order while internally traversing the two physical slices that may result from ring-buffer wrapping.

## Important APIs and Data Structures

- `Iter<'a, T>` stores two `slice::Iter<'a, T>` fields, `i1` and `i2`, representing remaining elements in logical order.
- `new` builds an iterator from the two slice iterators.
- `as_slices` exposes the not-yet-yielded contents as two immutable slices under the unstable `vec_deque_iter_as_slices` feature.
- Trait impls include `Debug`, `Default`, `Clone`, `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, unsafe `TrustedLen`, unsafe `TrustedRandomAccess`, and unsafe `TrustedRandomAccessNoCoerce`.

## Control Flow

Forward `next` consumes from `i1`. Once `i1` is empty, it swaps `i1` and `i2` and continues, optimizing for repeated calls through the first branch. `advance_by` follows the same pattern: advance through `i1`, then swap and continue through the second slice if needed.

Backward `next_back` consumes from the back of `i2`. Once `i2` is empty, it swaps the iterators and continues from the other physical slice. `advance_back_by`, `rfold`, and `try_rfold` mirror this reverse order.

`size_hint`, `len`, and `is_empty` sum both slice iterators. `fold` and `try_fold` process `i1` then `i2`. `last` delegates to `next_back`. `__iterator_get_unchecked` indexes into `i1` or `i2` based on the first slice length.

## Dependencies

The file depends on `core::iter::{FusedIterator, TrustedLen, TrustedRandomAccess, TrustedRandomAccessNoCoerce}`, `core::num::NonZero`, `core::ops::Try`, and `core::{fmt, mem, slice}`. It depends on the parent `VecDeque` implementation to supply the correct pair of slices.

## Integration Points

`Iter` is returned by `VecDeque::iter` and by `IntoIterator for &VecDeque`. It is used by formatting, equality, ordering, hashing, collection conversions, and any generic iterator consumers that exploit exact size or trusted random access.

The unstable `as_slices` API exposes internal split-slice structure to callers while allowing iteration to continue afterward.

## Risks

The iterator's safety depends on `i1` and `i2` being non-overlapping and in logical order. The unsafe trusted-random-access implementation requires exact length accounting and correct unchecked indexing.

The swap optimization must preserve order for mixed `next` and `next_back` calls. Incorrect swapping can duplicate or skip elements at the slice boundary.

Because `as_slices` returns the remaining contents, it must stay consistent after any combination of front and back consumption.

## Test and Build Signals

Relevant tests include iteration over contiguous and wrapped deques, alternating `next`/`next_back`, `advance_by` and `advance_back_by`, exact length and emptiness, clone/default behavior, `fold` and `try_fold`, `as_slices` after partial consumption, and trusted-random-access consumers such as collect optimizations.
