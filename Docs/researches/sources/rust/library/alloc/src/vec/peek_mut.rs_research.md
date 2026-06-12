# Research: sources/rust/library/alloc/src/vec/peek_mut.rs

## Purpose

`peek_mut.rs` implements the unstable `Vec::peek_mut` guard, a small wrapper that exposes a mutable reference to the last vector element and can pop that element while the guard owns the mutable vector borrow.

## Important APIs/Data Structures

- `PeekMut<'a, T, A = Global>` stores `vec: &'a mut Vec<T, A>`.
- `PeekMut::new` returns `None` for empty vectors and `Some(PeekMut)` otherwise.
- `PeekMut::pop(this)` consumes the guard and returns the last element.
- `Deref`, `DerefMut`, and `Debug` expose the last item as `&T`, `&mut T`, and debug tuple output.

## Control Flow

Construction checks `Vec::is_empty` once. Deref operations compute `idx = vec.len() - 1` and use unchecked indexing because construction guarantees non-empty state and the guard keeps exclusive access to the vector. `pop` consumes the guard and calls `Vec::pop().unwrap_unchecked()` under the same invariant.

## Dependencies

The module depends on `core::ops::{Deref, DerefMut}`, `crate::fmt`, `crate::alloc::{Allocator, Global}`, and `super::Vec`.

## Integration Points

`mod.rs` re-exports `PeekMut` under `vec_peek_mut` and implements `Vec::peek_mut` by calling this constructor. It mirrors the ergonomics of heap-like peek guards but for the final vector slot.

## Risks

The unsafe indexing and unchecked pop rely on `PeekMut` being unconstructible for empty vectors outside this module. Any future method that changes vector length through the guard must preserve the non-empty invariant before deref or pop. Because the guard holds `&mut Vec`, it prevents external mutation while alive.

## Test/Build Signals

Build signals are feature-gated compilation under `vec_peek_mut` and allocator API generics. Behavioral tests should cover empty vectors returning `None`, deref and mutation of the last element, `PeekMut::pop`, and debug formatting.
