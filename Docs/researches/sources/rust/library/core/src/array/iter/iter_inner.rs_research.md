# Research: sources/rust/library/core/src/array/iter/iter_inner.rs

## Purpose

`array/iter/iter_inner.rs` contains the internal engine behind `array::IntoIter`. It owns the initialized-range invariant for partially consumed array storage, implements safe dropping of remaining elements, and provides iterator-like operations over an unsized `MaybeUninit` slice view.

## Important APIs and Data Structures

- `PartialDrop` is a private trait that drops the initialized `IndexRange` for either `[MaybeUninit<T>]` or `[MaybeUninit<T>; N]`.
- `pub(super) struct PolymorphicIter<DATA: ?Sized>` stores `alive: IndexRange` and `data: DATA`.
- `PolymorphicIter<[MaybeUninit<T>; N]>::empty` creates an iterator with no live elements and fully uninitialized storage.
- `unsafe fn new_unchecked` constructs an iterator from caller-provided storage and an initialized alive range.
- `Clone` for sized `PolymorphicIter` clones only the currently alive elements into a new iterator starting at offset zero.
- Unsized methods expose `as_slice`, `as_mut_slice`, `next`, `next_back`, folds, and advancing operations.

## Control Flow

Construction records which positions in `data` are alive. `next` removes the first index from `alive` and then `assume_init_read`s that element. `next_back` mirrors this from the end. `advance_by` and `advance_back_by` remove a prefix or suffix range from `alive`, drop those initialized elements, and return a `NonZero` shortfall if fewer than the requested count existed.

`try_fold` and `try_rfold` delegate to `IndexRange` traversal. The range traversal removes each index before the closure receives the element, so a panic or short-circuit will not cause that moved-out element to be dropped twice. When the inner iterator itself is dropped, `Drop` calls `partial_drop` on exactly the remaining alive range.

## Dependencies

The file depends on `MaybeUninit` for storage, `IndexRange` for the alive interval and range operations, `NonZero` for advance residuals, `Try` and `NeverShortCircuit` for fold plumbing, `iter::zip` for cloning alive values, and `fmt` for the internal debug representation. It relies on `MaybeUninit` slice methods such as `assume_init_ref`, `assume_init_mut`, `assume_init_read`, and `assume_init_drop`.

## Integration Points

This module is private to `array/iter.rs`. The public `IntoIter` stores the sized form and temporarily views it as the unsized form so all iteration logic works independent of the const length. `array/mod.rs` indirectly depends on this through `IntoIter::new_unchecked` for partial arrays returned by chunking APIs.

## Risks

All soundness rests on the invariant that `data[alive]` contains initialized values and data outside `alive` must never be read or dropped. The methods deliberately update `alive` before reading or dropping to survive panics; reversing that order would create double-drop risk. Clone must keep the target alive range accurate after each successful clone so panic cleanup drops only already cloned values. The unsized design also means method boundaries must respect the same invariants without relying on compile-time array length.

## Test and Build Signals

Good signals include tests with elements whose `Drop` counts are observable, panicking clone or fold closures, front and back consumption in mixed orders, `advance_by` shortfalls, `as_slice`/`as_mut_slice` after partial consumption, and zero-length or zero-sized element arrays. Miri-style validation is especially valuable for moved-out `MaybeUninit` slots and panic paths.
