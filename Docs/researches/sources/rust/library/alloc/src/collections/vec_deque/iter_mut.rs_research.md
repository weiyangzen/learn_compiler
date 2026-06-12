# Research: sources/rust/library/alloc/src/collections/vec_deque/iter_mut.rs

## Purpose

`vec_deque/iter_mut.rs` implements `VecDeque::IterMut`, the mutable borrowing iterator over deque elements. It exposes each element exactly once in logical order while internally traversing the two non-overlapping mutable slices of the ring buffer.

## Important APIs and Data Structures

- `IterMut<'a, T>` stores `slice::IterMut<'a, T>` fields `i1` and `i2`.
- `new` constructs the iterator from the deque's two mutable slice iterators.
- Unstable slice-view APIs include `into_slices`, `as_slices`, and `as_mut_slices`.
- Trait impls include `Debug`, `Default`, `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, unsafe `TrustedLen`, unsafe `TrustedRandomAccess`, and unsafe `TrustedRandomAccessNoCoerce`.

## Control Flow

Forward iteration consumes mutable references from `i1`, swapping `i1` and `i2` once the first slice is exhausted. `advance_by`, `fold`, and `try_fold` process the same logical order.

Reverse iteration consumes from the back of `i2`, swapping after it is exhausted. `advance_back_by`, `rfold`, and `try_rfold` process the reverse logical order.

`into_slices` consumes the iterator and returns the remaining mutable slices with the original deque lifetime. `as_slices` provides shared views of remaining elements, while `as_mut_slices` returns mutable slices tied to `&mut self` to avoid aliasing with future iterator use. `__iterator_get_unchecked` indexes through `i1` and `i2` for trusted random access.

## Dependencies

The file depends on `core::iter::{FusedIterator, TrustedLen, TrustedRandomAccess, TrustedRandomAccessNoCoerce}`, `core::num::NonZero`, `core::ops::Try`, and `core::{fmt, mem, slice}`. The parent deque must provide two disjoint mutable slices in logical order.

## Integration Points

`IterMut` is returned by `VecDeque::iter_mut` and by `IntoIterator for &mut VecDeque`. It supports in-place mutation across generic iterator consumers and exposes unstable APIs for inspecting or mutating the remaining split slices.

The unsafe trusted-random-access marker enables optimized iterator pipelines that rely on exact indexing without side effects.

## Risks

Mutable aliasing is the central risk. The two slice iterators must never overlap, and the slice-view methods must ensure returned `&mut [T]` references cannot coexist with iterator operations in a way that yields duplicate mutable access.

The swap logic must preserve logical order for mixed forward and backward iteration. Trusted random access is unsafe if length accounting or unchecked indexing is wrong.

`as_mut_slices` returns mutable views of all remaining elements, so any later iteration must respect the borrow restrictions enforced by the method signature.

## Test and Build Signals

Relevant tests include mutating through forward, reverse, and mixed iteration; wrapped and contiguous storage; exact length updates; `advance_by` and `advance_back_by`; fold/try-fold behavior; `into_slices`, `as_slices`, and `as_mut_slices` after partial consumption; and Miri checks for aliasing-sensitive paths.
