# Research: sources/rust/library/alloc/src/collections/vec_deque/drain.rs

## Purpose

`vec_deque/drain.rs` implements `VecDeque::Drain`, the iterator that removes a selected logical range from a deque while yielding removed elements. It is responsible for dropping unconsumed drained elements and repairing the deque's head, tail, and length when iteration stops.

## Important APIs and Data Structures

- `Drain<'a, T, A = Global>` stores a raw `NonNull<VecDeque<T, A>>`, `drain_len`, current logical `idx`, `tail_len`, `remaining`, and `PhantomData<&'a T>` for covariance.
- `Drain::new` temporarily sets `deque.len` to `drain_start`, hiding the drained range and tail from the source deque.
- `as_slices` computes physical buffer slices for the not-yet-yielded drained elements.
- Iterator impls provide `next`, `next_back`, exact `size_hint`, `ExactSizeIterator`, and `FusedIterator`.
- `Drop` uses a nested `DropGuard` to drop remaining drained elements and close the hole.

## Control Flow

Construction records the original length, computes the tail length after the drained range, sets the source deque's visible length to the head segment, and initializes iteration over the drained range.

`next` converts the current logical index to a wrapped physical index, increments `idx`, decrements `remaining`, and reads the element out of the buffer. `next_back` decrements `remaining`, converts the back logical index, and reads from there.

On drop, any unyielded drained elements are dropped in place. The guard then repairs the deque by calculating `head_len`, `tail_len`, and `new_len`. If the element type is zero-sized, only length is adjusted. Otherwise, if both head and tail exist, it moves the shorter side with `wrap_copy` to close the gap. Empty drains reset `head` to zero; moving the head side adjusts `head` by `drain_len`; all cases finish by restoring `len`.

## Dependencies

The file depends on `core::iter::FusedIterator`, `core::marker::PhantomData`, `core::mem::{self, SizedTypeProperties}`, `core::ptr::NonNull`, `core::{fmt, ptr}`, `super::VecDeque`, `super::index::WrappedIndex`, and `crate::alloc::{Allocator, Global}`.

It relies on internal `VecDeque` methods such as `slice_ranges`, `buffer_range`, `to_wrapped_index`, `buffer_read`, and `wrap_copy`.

## Integration Points

`Drain` is created by `VecDeque::drain` in the parent implementation. It integrates with the deque's ring-buffer layout and must preserve `VecDeque` invariants even if the drain iterator is partially consumed, consumed from both ends, forgotten after construction, or dropped during unwinding.

The codegen comment references `tests/codegen-llvm/vecdeque-drain.rs`, indicating that branch structure and cold marking are also performance-sensitive.

## Risks

The main risks are unsafe buffer reads, double-drop avoidance, and deque repair after partial iteration. `idx`, `remaining`, `drain_len`, and `tail_len` must describe the same logical range at all times.

The source deque has a deliberately shortened `len` while draining, so any repair bug can leak tail elements, expose moved-out drained elements, or corrupt head wrapping. ZST handling is special because no memory movement is needed but logical length still changes.

Panic during element drop is handled through `DropGuard`; changes must preserve that guard's ability to finish structural repair.

## Test and Build Signals

Relevant signals include `VecDeque::drain` tests for full, front, back, middle, wrapped, partial, double-ended, and ZST drains; leak/drop-count tests for unconsumed drains; panic-unwind tests during element drop; and codegen checks for optimized front/back drain paths.

Build signals include allocator-generic compilation and successful use of unstable internal iterator methods and wrapped-index helpers.
