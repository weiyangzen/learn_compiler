# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/replaces_double.rs

## Purpose

Nested replacement aliases: `Wrapper_Type`, `Rooted_MaybeWrapped`, `Wrapper_Wrapped`, and `Rooted` verify double replacement paths. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `Wrapper_Wrapped`, `Rooted`; type aliases: `Wrapper_Type`, `Rooted_MaybeWrapped`; representation attributes: `repr(C)`; Several generated `Default` impls use zero-initialization, which is part of the expected bindgen shape for plain layout structs.

## Control Flow

Default construction allocates uninitialized storage, zero-fills the complete object, and assumes initialization, matching bindgen expectations for C-compatible POD layouts.

## Dependencies

`PhantomData`/`UnsafeCell` markers for generic ownership and variance; `MaybeUninit` and zero-fill default constructors.

## Integration Points

Integrates with the bindgen expectation suite as the canonical Rust output for this header scenario.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
