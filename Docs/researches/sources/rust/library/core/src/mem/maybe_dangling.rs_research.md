# Research: sources/rust/library/core/src/mem/maybe_dangling.rs

## Purpose

This unstable file defines `MaybeDangling<P>`, a transparent wrapper that allows references and boxes inside the wrapped value to be dangling while the wrapper itself is moved, forgotten, or stored internally.

## Important APIs/Data Structures

- `pub struct MaybeDangling<P: ?Sized>(P)` is `#[repr(transparent)]`, public-transparent, and marked as the `maybe_dangling` lang item.
- `MaybeDangling::new(x)` wraps sized values.
- `as_ref` and `as_mut` return references to the inner value and are safe APIs, but their documentation states they are UB if the inner value is actually dangling.
- `into_inner(self)` extracts the wrapped value by `ptr::read` followed by `mem::forget(self)`.
- `StructuralPartialEq` is implemented for all `?Sized` inner types.

## Control Flow

The wrapper has almost no runtime behavior. `new` stores the value directly. `as_ref`/`as_mut` borrow the inner field. `into_inner` reads the field from `self`, forgets the wrapper to avoid a second drop path, and returns the value. The intended behavior is mostly in compiler validity semantics via the lang item.

## Dependencies

The module depends on `StructuralPartialEq`, `mem`, and `ptr`. It is used by `ManuallyDrop` so destructor-suppressed values can be represented without reasserting ordinary non-dangling ownership invariants at move/forget boundaries.

## Integration Points

`mem/mod.rs` re-exports `MaybeDangling`, and `manually_drop.rs` stores its inner value in `MaybeDangling<T>`. The comments connect it to RFC-style semantics for dangling references/boxes and to `mem::forget` patterns where simply moving an invalidated `Box` would otherwise be UB.

## Risks

`MaybeDangling` does not make arbitrary invalid values valid: references and boxes must still be non-null, aligned, and have valid bit patterns. It also does not suppress destructors, so dropping a dangling inner value can be UB if drop observes it. Safe methods can become UB if called when the inner value dangles, so this wrapper is suitable for internal invariants, not for returning dangling values to safe clients.

## Test/Build Signals

Signals include compiler/Miri tests for dangling validity semantics, `ManuallyDrop` integration tests, structural-match tests, and const extraction tests. Since the semantics are lang-item/compiler-dependent and the comment has a FIXME about implementation, runtime tests alone may not prove intended behavior.
