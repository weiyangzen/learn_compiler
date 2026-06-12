# Research: sources/rust/library/core/src/pin.rs

## Purpose

This file defines `core::pin`, the core library contract for pinning values to stable memory locations. It is both a long-form specification of pinning semantics and the implementation of the `Pin<Ptr>` wrapper, the `pin!` local-pinning macro, and the unstable `PinCoerceUnsized` trait. The module is foundational for address-sensitive values such as compiler-generated futures, coroutines, intrusive data structures, and manually projected pinned fields.

## Important APIs and Data Structures

- `Pin<Ptr>` is a `#[repr(transparent)]`, `#[fundamental]`, `#[lang = "pin"]` wrapper with one private field, `pointer: Ptr`. Its ABI/layout is promised to match `Ptr`.
- Safe constructors and escape hatches include `Pin::new` and `Pin::into_inner`, both gated on `Ptr: Deref<Target: Unpin>`.
- Unsafe constructors and accessors include `Pin::new_unchecked`, `Pin::into_inner_unchecked`, `Pin<&mut T>::get_unchecked_mut`, `Pin<&T>::map_unchecked`, and `Pin<&mut T>::map_unchecked_mut`.
- Reborrowing/projection helpers include `as_ref`, `as_mut`, `as_deref_mut`, `into_ref`, `get_ref`, `get_mut`, `static_ref`, and `static_mut`.
- `set` overwrites the pinned pointee after dropping the old value, preserving the pinning contract because no same-typed value is moved out.
- Trait implementations forward equality, ordering, hashing, formatting, `Deref`, limited `DerefMut`, `CoerceUnsized`, `DispatchFromDyn`, `DerefPure`, and `LegacyReceiver` behavior through the wrapped pointer.
- `PinCoerceUnsized` is an unsafe unstable trait describing pointer/wrapper types where pinned unsizing can preserve concrete deref target identity.
- `pin!` uses `super let` and `Pin::new_unchecked(&mut pinned)` to pin an expression in local storage and includes a hidden type-constraint helper to prevent unsound coercions.
- The sibling module `pin/unsafe_pinned.rs` is included and re-exported as unstable `UnsafePinned`.

## Control Flow

Most runtime methods are thin wrappers around pointer construction, dereferencing, or forwarding. The significant control flow is in API gating: safe flows require `Unpin` or immutable access, while unsafe flows place long-lived pinning obligations on the caller. `as_ref` and `as_mut` reborrow the existing pin by dereferencing `Ptr` and immediately wrapping the result with `new_unchecked`. `Deref` delegates through `as_ref().get_ref()`, and the non-doc `DerefMut` implementation routes through an internal helper trait to block downstream malicious `DerefMut` impls for `Pin`.

The `pin!` macro expands to a labelled block, binds the value to an unnamed local via `super let`, and breaks with a `Pin<&mut T>`. The unreachable helper call after the break exists only to force the macro result type and prevent type annotations from adding deref coercions that would violate pinning invariants.

## Dependencies

The implementation depends on `crate::cmp`, `crate::fmt`, `crate::hash`, marker traits such as `Unpin`, pointer traits such as `Deref`, `DerefMut`, `DerefPure`, `CoerceUnsized`, `DispatchFromDyn`, and receiver plumbing through `LegacyReceiver`. The documentation links to `Future`, `Box`, `Rc`, `Arc`, `UnsafeCell`, `Drop`, `mem`, and collection types, but these are mainly explanatory. Compiler integration is explicit through lang items, rustc attributes, diagnostic items, stability attributes, and macro transparency attributes.

## Integration Points

`Pin` is the type-level contract used by `Future::poll`, coroutine resume APIs, local pinning in `no_std`, async lowering, smart pointer pinning APIs in `alloc`/`std`, and pinned projection patterns in downstream crates. The compiler knows the `Pin` lang item, the `pin!` diagnostic item, and the hidden `new_unchecked` lang item. The module also constrains trait coherence around `DerefMut` for `Pin`, which is important for downstream soundness and semver.

## Risks

The largest risks are soundness risks, not algorithmic complexity. `new_unchecked`, unchecked projection, and unchecked mutable access can make safe code unsound if the caller later moves, invalidates, aliases, or exposes the pointee incorrectly. The file explicitly avoids deriving forwarding traits that would expose `&self.pointer` to untrusted trait impls. `CoerceUnsized` and `PinCoerceUnsized` are sensitive because unsizing must not change the concrete pinned target in a way that undermines pinning. The `pin!` macro has a documented coercion footgun and includes a dedicated unreachable helper for that reason. Documentation examples are part of the public contract and must stay synchronized with subtle pin/drop/projection semantics.

## Test and Build Signals

The file is heavily covered by rustdoc examples, compile-fail examples, stability checks, lang-item checks, and compiler/library tests around pinning, futures, macro expansion, and unsafe-code soundness. Build signals include successful `core` compilation, rustdoc link validation, feature-gate validation for unstable items, const-stability validation for const methods, and UI tests for `pin!` lifetime/coercion diagnostics.
