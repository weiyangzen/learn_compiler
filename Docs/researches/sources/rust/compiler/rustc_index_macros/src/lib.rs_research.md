# Research: sources/rust/compiler/rustc_index_macros/src/lib.rs

## Purpose

This file is the proc-macro crate root. It exposes `newtype_index!`, documents accepted attributes, and delegates macro expansion to `newtype.rs`.

## Important APIs/Data Structures

The public API is `#[proc_macro] pub fn newtype_index(input: TokenStream) -> TokenStream`. Supported macro attributes include `stable_hash`, `encodable`, `orderable`, `debug_format`, `max`, and `gate_rustc_only`.

## Control Flow

Compilation conditionally enables internal nightly features. When the macro is invoked, `newtype_index` receives a compiler `TokenStream` and returns `newtype::newtype(input)`. Under the `nightly` feature, `allow_internal_unstable` permits generated code to use unstable features such as `step_trait` and `pattern_types`.

## Dependencies

The file depends on `proc_macro::TokenStream` and the local `newtype` module. Generated output references `rustc_index`, `rustc_serialize`, and `rustc_data_structures` only when the caller requests corresponding attributes.

## Integration Points

`rustc_index` re-exports this macro. Callers use it to define compact typed index wrappers that implement `Idx` and optional compiler traits.

## Risks

Documentation and implementation must stay aligned. Attribute changes affect many downstream typed-index definitions. Nightly-only generated code is feature-gated but still tightly coupled to compiler internals.

## Test/Build Signals

Signals come from macro expansion in `rustc_index` tests and any compiler crate that uses generated indices with optional ordering, hashing, or encoding.
