# Research: sources/rust/library/core/src/mem/manually_drop.rs

## Purpose

This file defines `ManuallyDrop<T>`, the stable transparent wrapper that suppresses automatic destructor execution while preserving `T`'s layout and bit validity.

## Important APIs/Data Structures

- `pub struct ManuallyDrop<T: ?Sized> { value: MaybeDangling<T> }` is `#[repr(transparent)]`, a lang item, and public-transparent to rustc.
- `ManuallyDrop::new(value)` wraps a value.
- `ManuallyDrop::into_inner(slot)` consumes the wrapper and returns `T`.
- Unsafe `ManuallyDrop::take(&mut slot)` semantically moves out `T` while leaving the wrapper usable at the type level.
- Unsafe `ManuallyDrop::drop(&mut slot)` drops the contained value in place.
- `Deref` and `DerefMut` expose safe references to the contained value.
- Trait impls mirror the inner value for `Eq`, `PartialEq`, `Ord`, `PartialOrd`, and `Hash`; `StructuralPartialEq` is implemented unconditionally for `?Sized`.

## Control Flow

`new` wraps through `MaybeDangling::new`. `into_inner` reads through a raw pointer to avoid dropping the wrapper and to preserve desired move semantics. `take` uses `ptr::read` from `MaybeDangling::as_ref`; the caller must prevent later reuse or double-drop. `drop` calls `ptr::drop_in_place` through `MaybeDangling::as_mut`. Safe deref and comparison/hash impls assume the inner value is still live and non-dangling.

## Dependencies

The module depends on ordering and hash traits, `Destruct`, `StructuralPartialEq`, `MaybeDangling`, `Deref`, `DerefMut`, `DerefPure`, and `ptr`. `MaybeDangling` is important because it allows wrappers such as `ManuallyDrop<Box<T>>` to be moved or forgotten in scenarios where ordinary validity checks around dangling ownership would be too strict.

## Integration Points

`mem/mod.rs` re-exports `ManuallyDrop`; `MaybeUninit`, `DropGuard`, transmutation helpers, and unsafe ownership-transfer patterns use it. The lang item lets compiler and library code recognize destructor suppression. Public APIs can safely deref only while their invariants ensure the inner value has not already been manually dropped.

## Risks

The main risks are exposing a manually dropped value through safe APIs, moving a wrapper whose generic contents include `Box` after manual drop, deriving traits on public structures containing dropped `ManuallyDrop` fields, and calling `take`/`drop` more than once. Because layout equals `T`, `ManuallyDrop` does not permit invalid bit patterns; `MaybeUninit` is required for uninitialized memory.

## Test/Build Signals

Signals include libcore tests for destructor suppression, `into_inner`, `take`, deref, trait impls, unsized use, and const behavior; Miri tests for double-drop/use-after-drop hazards; and compile/UI tests for stability and lang item behavior. Tests should also cover interaction with `MaybeUninit` and `DropGuard`.
