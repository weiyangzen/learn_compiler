# Research: sources/rust/library/alloc/src/collections/vec_deque/splice.rs

## Purpose

This file implements the unstable `VecDeque::splice` iterator. A `Splice` drains a selected range from a deque, yields removed elements, and on drop inserts replacement iterator elements into the drained gap while preserving the tail.

## Important APIs/Data Structures

- `Splice<'a, I, A = Global>` stores `drain: Drain<'a, I::Item, A>` and `replace_with: I`.
- `Iterator`, `DoubleEndedIterator`, and `ExactSizeIterator` delegate removed-element iteration to the embedded `Drain`.
- `Drop for Splice` performs the replacement insertion after all drained elements are discarded or consumed.
- Private `Drain` helpers `fill` and `move_tail` are implemented here for splice drop logic.

## Control Flow

Dropping a splice first exhausts the drain so `Drain::drop` will not read already-drained memory. If there is no tail behind the drained range, replacement values can simply extend the deque. Otherwise, drop tries to fill the existing drained hole with replacement elements. If more replacement elements remain, it uses the replacement iterator lower bound to move the tail farther back, fills again, then collects any still-remaining elements into a `Vec` to learn the exact count, moves the tail once more, and fills the final gap. `Drain::drop` then performs any final tail restoration and length repair.

`Drain::fill` writes replacement items into the logical drained range and increments deque length as each item is initialized. `Drain::move_tail` calculates the actual deque length hidden by the active drain, reserves raw capacity if needed, repairs the ring layout through `handle_capacity_increase`, shifts the tail by `additional`, and updates `drain_len`.

## Dependencies

The file depends on `core::alloc::Allocator`, `crate::alloc::Global`, `crate::collections::vec_deque::Drain`, and `crate::vec::Vec`. It uses private `Drain` and `VecDeque` fields/methods such as `tail_len`, `drain_len`, `deque`, `buffer_write`, `wrap_copy`, `to_wrapped_index`, `buf.reserve`, and `handle_capacity_increase`.

## Integration Points

`mod.rs` exposes `Splice` and constructs it from unstable `VecDeque::splice`. The implementation is tightly coupled to `drain.rs`, because splice reuses drain's temporary length reduction and tail movement model. Replacement collection uses `Vec` only when the iterator has more elements than the first size-hint pass can account for.

## Risks

This code is high risk because it mutates a partially drained deque during `Drop`. Capacity reservation cannot use the normal `VecDeque::reserve` path directly while `len` is temporarily shortened, so `move_tail` manually computes actual length and repairs capacity growth. Incorrect `drain_len`, `tail_len`, or `len` updates can produce holes, duplicate live elements, leaks, or reads from deallocated memory. Replacement iterators that panic, allocate, or provide poor size hints stress panic-safety and tail restoration.

## Test/Build Signals

This module is gated behind unstable `deque_extend_front` and `not(no_global_oom_handling)`. The listed `tests.rs` covers `drain` heavily, but direct splice coverage is not visible in the inspected vec_deque tests, so feature-enabled tests or dedicated splice tests are important build signals. Doctests in the file compile only when the unstable feature is enabled.
