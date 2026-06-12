# Research: sources/rust/library/alloc/src/collections/btree/borrow.rs

## Purpose

This file defines `DormantMutRef`, a small unsafe helper that models temporarily dormant unique borrows. It lets BTree internals perform complex reborrow control flows that the Rust borrow checker cannot express directly while preserving stacked-borrow intent.

## Important APIs/data structures

- `DormantMutRef<'a, T>` stores `NonNull<T>` plus `PhantomData<&'a mut T>`.
- `new(t: &'a mut T) -> (&'a mut T, Self)` captures the original mutable borrow and returns a reborrow with the same lifetime at the type level.
- Unsafe `awaken(self) -> &'a mut T` consumes the dormant token and recreates the original unique borrow.
- Unsafe `reborrow(&mut self) -> &'a mut T` recreates a mutable borrow without consuming the token.
- Unsafe `reborrow_shared(&self) -> &'a T` recreates a shared borrow.
- Unsafe `Send` and `Sync` impls mirror whether `&'a mut T` is `Send` or `Sync`.

## Control flow

`new` converts the incoming mutable reference to `NonNull`, creates a new mutable reference from the raw pointer, and stores the raw pointer in the dormant token. Later, callers can awaken or reborrow from the token only after the prior reborrow and all derived references are no longer used. The type itself cannot enforce that dynamic condition; the unsafe methods make the caller prove it.

## Dependencies

The implementation depends only on `core::ptr::NonNull` and `core::marker::PhantomData`. Tests are included through `#[cfg(test)] mod tests`.

## Integration points

BTree navigation and balancing code uses this pattern when it needs to hold onto the ability to return to an earlier mutable reference after descending or otherwise reborrowing through nodes. It encapsulates raw pointer reconstruction in one module rather than spreading it across tree algorithms.

## Risks

Using `awaken`, `reborrow`, or `reborrow_shared` while the active reborrow is still used creates aliasing UB. The lifetime returned by `new` is intentionally too broad for the actual dynamic scope, so all correctness is in caller discipline. Send/Sync must continue matching mutable-reference semantics.

## Test/build signals

The sibling test file checks nested dormant borrows are awakened in LIFO order and can mutate the original value. Deeper validation should include Miri stacked-borrows tests for BTree use sites because ordinary unit tests cannot prove aliasing soundness.
