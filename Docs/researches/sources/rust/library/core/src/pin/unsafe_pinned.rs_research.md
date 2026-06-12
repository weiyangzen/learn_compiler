# Research: sources/rust/library/core/src/pin/unsafe_pinned.rs

## Purpose

This file defines the unstable `UnsafePinned<T>` primitive wrapper. It is an internal building block for types that need `UnsafeCell`-like interior mutability plus a stronger statement that `&mut UnsafePinned<T>` does not imply unique access. It is intended for low-level libraries that combine aliasing mutable references with pinning-based soundness.

## Important APIs and Data Structures

- `UnsafePinned<T: ?Sized>` is `#[lang = "unsafe_pinned"]`, `#[repr(transparent)]`, and contains `value: UnsafeCell<T>`.
- `UnsafePinned::new(value)` constructs the wrapper in const contexts.
- `UnsafePinned::into_inner(self)` consumes the wrapper and returns `T`.
- `get_mut_pinned(self: Pin<&mut Self>) -> *mut T` exposes a raw mutable pointer while making the pinning requirement visible in the receiver type.
- `get_mut_unchecked(&mut self) -> *mut T`, `get(&self) -> *mut T`, `raw_get(*const Self) -> *mut T`, and `raw_get_mut(*mut Self) -> *mut T` expose raw pointers without creating stronger reference guarantees.
- `UnsafePinned<T>` is `!Unpin`, has a manual `unsafe impl<T: Sync> Sync`, implements `Default`, const `From<T>`, `Debug`, `CoerceUnsized`, and `DispatchFromDyn`.

## Control Flow

The methods are direct wrappers over `UnsafeCell` or pointer casts. Construction stores `UnsafeCell::new(value)`. `into_inner` delegates to `UnsafeCell::into_inner`. The pinned access path calls `Pin::get_unchecked_mut` only to reach the wrapper and then returns a raw pointer; it does not unpin the inner value. Raw accessor methods avoid creating temporary references by casting the wrapper pointer to the inner `T` pointer.

## Dependencies

The file depends on `UnsafeCell`, `Unpin`, `Pin`, `fmt`, `ptr`, `CoerceUnsized`, and `DispatchFromDyn`. It mirrors some `UnsafeCell` behavior but deliberately changes the synchronization and pinning surface. It also relies on lang-item and feature-gate attributes for compiler recognition.

## Integration Points

`UnsafePinned` is re-exported from `core::pin` under the `unsafe_pinned` feature. It is meant to be embedded inside other public abstractions, usually without exposing the field directly. Those abstractions are expected to use `Pin` in safe APIs so aliasing mutable references cannot be used to move or invalidate data that other aliases rely on. `CoerceUnsized` and `DispatchFromDyn` support wrapper ergonomics for unsizing and dyn-compatible receivers.

## Risks

The central risk is aliasing unsoundness. The type explicitly opts out of the usual uniqueness meaning of `&mut`, so exposing `&mut Wrapper` to generic code can still be unsound because generic functions such as swap/replacement assume unique ownership of the underlying memory. The manual `Sync` behavior and `!Unpin` default are contract-heavy and must remain consistent with the intended aliasing model. The `DispatchFromDyn` impl is marked with a FIXME asking whether copied `UnsafeCell` logic remains sound.

## Test and Build Signals

Build signals include feature-gate checks for `unsafe_pinned`, lang-item validation, const-eval checks for const constructors/accessors, trait coherence checks for `CoerceUnsized` and `DispatchFromDyn`, and rustdoc examples using the unstable feature. Soundness validation likely comes from Miri/UI tests around aliasing, pinning, and auto-trait behavior rather than from ordinary unit tests.
