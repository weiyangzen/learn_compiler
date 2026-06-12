# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/replace_template_alias.rs

## Purpose

Template alias replacement: `JS_detail_MaybeWrapped` aliases into the generated `JS_Rooted` wrapper shape. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `JS_Rooted`; type aliases: `JS_detail_MaybeWrapped`; representation attributes: `repr(C)`; Several generated `Default` impls use zero-initialization, which is part of the expected bindgen shape for plain layout structs.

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
