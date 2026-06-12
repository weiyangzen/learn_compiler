# Research: sources/rust/library/alloc/src/collections/vec_deque/into_iter.rs

## Purpose

`vec_deque/into_iter.rs` implements `VecDeque::IntoIter`, the owning iterator produced when a `VecDeque` is consumed. It yields elements by value from either end and provides optimized folding, chunk extraction, and exact length behavior.

## Important APIs and Data Structures

- `IntoIter<T, A = Global>` wraps an owned `VecDeque<T, A>` named `inner`.
- `new` constructs the iterator from a deque; `into_vecdeque` returns the remaining deque.
- Iterator APIs include `next`, `size_hint`, `advance_by`, `count`, `try_fold`, `fold`, `last`, and `next_chunk`.
- Double-ended APIs include `next_back`, `advance_back_by`, `try_rfold`, and `rfold`.
- Trait impls include `Debug`, `Clone`, `ExactSizeIterator`, `FusedIterator`, and unsafe `TrustedLen`.

## Control Flow

Simple forward and backward iteration delegates to `pop_front` and `pop_back`. `advance_by` clears the deque if asked to skip past the end or drains the first `n` elements otherwise. `advance_back_by` similarly clears or truncates from the back.

`try_fold` and `try_rfold` avoid repeated pop calls by iterating over the deque's two physical slices. A local guard tracks how many elements have been read with `ptr::read`; on scope exit it reduces `len` and adjusts `head` for forward folding. This preserves ownership if folding short-circuits or panics.

`next_chunk` copies up to `N` elements from the head slice and then tail slice into a `MaybeUninit` array. If enough elements exist, it advances `head`, reduces `len`, and returns an initialized array. If not, it drains the deque and returns an `array::IntoIter` over the initialized prefix.

## Dependencies

The file depends on `core::iter::{FusedIterator, TrustedLen}`, `core::mem::MaybeUninit`, `core::num::NonZero`, `core::ops::Try`, `core::{array, fmt, ptr}`, `super::VecDeque`, `super::index::WrappedIndex`, and `crate::alloc::{Allocator, Global}`.

It relies on internal deque fields and methods including `len`, `head`, `as_slices`, `to_wrapped_index`, `pop_front`, `pop_back`, `clear`, `drain`, and `truncate`.

## Integration Points

`IntoIter` is the associated iterator for `IntoIterator for VecDeque<T, A>` in the parent module. It integrates with generic iterator consumers that depend on exact size, double-ended iteration, trusted length, chunking, and try-fold short-circuiting.

The owning iterator preserves the allocator by keeping the original deque as its backing storage until the iterator is dropped or converted back through `into_vecdeque`.

## Risks

The optimized fold and chunk paths use `ptr::read` and manual length/head updates. If the guard accounting is wrong, elements can be leaked, double-dropped, or yielded twice after short-circuiting.

Wrapped storage means logical order may span two physical slices; `try_fold`, `try_rfold`, and `next_chunk` must process head and tail in the correct direction. The insufficient-elements branch of `next_chunk` must accurately report the initialized prefix.

Skipping through `drain` and `truncate` must preserve drop semantics for skipped elements.

## Test and Build Signals

Relevant signals include tests for consuming iteration in both directions, exact `len`/`is_empty`, skipping beyond length, `last`, `count`, fold/try-fold short-circuit behavior, wrapped buffers, `next_chunk` success and partial failure, ZSTs, and allocator-generic deques. Miri is especially useful for the raw-read and `MaybeUninit` paths.
