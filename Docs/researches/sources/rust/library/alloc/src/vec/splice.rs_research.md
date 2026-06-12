# Research: sources/rust/library/alloc/src/vec/splice.rs

## Purpose

`splice.rs` implements `Vec::splice`, an iterator that yields removed elements and, when dropped, inserts replacement elements into the drained range while preserving the vector tail.

## Important APIs/Data Structures

- `Splice<'a, I, A = Global>` stores a `Drain<'a, I::Item, A>` and the replacement iterator `I`.
- `Iterator`, `DoubleEndedIterator`, and `ExactSizeIterator` delegate removed-element iteration to `Drain`.
- `Drop for Splice` performs the actual replacement insertion after any remaining drained elements are consumed.
- Private `Drain::fill` writes replacement elements into the drained hole.
- Private `Drain::move_tail` reserves additional capacity and shifts the tail right.

## Control Flow

Dropping a `Splice` first drains and drops any unconsumed removed elements, then clears `drain.iter` to a safe empty slice. If there is no tail, it simply extends the vector with replacements. Otherwise it fills the existing hole, optionally moves the tail by the replacement iterator's lower size hint, fills again, then collects any remaining replacements to learn the exact count and moves/fills once more. `Drain::drop` later restores the tail and final length as needed.

## Dependencies

The file depends on `core::ptr`, `super::{Drain, Vec}`, and `crate::alloc::{Allocator, Global}`.

## Integration Points

`mod.rs` re-exports `Splice` and implements `Vec::splice` by constructing a `Drain` plus replacement iterator. It shares tail management with `Drain` internals and with allocator-aware vector reserve logic.

## Risks

The implementation manipulates uninitialized holes, raw pointer copies, and vector length. Incorrect length or tail bookkeeping can double-drop removed elements, leak replacements, or copy overlapping memory incorrectly. The reset of `drain.iter` protects `Drain::drop` from pointer offset assumptions after replacement work.

## Test/Build Signals

Signals include splice tests for shorter, equal, and longer replacement iterators; partial consumption before drop; empty-tail and nonempty-tail ranges; panic/drop accounting in replacement iterators; and Miri checks for pointer and initialization invariants.
