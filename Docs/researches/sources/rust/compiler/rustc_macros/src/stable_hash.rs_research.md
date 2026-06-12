# Research: sources/rust/compiler/rustc_macros/src/stable_hash.rs

## Purpose

This derive helper emits `StableHash` implementations for compiler data structures. It supports normal generic-bound derivation and a no-context mode that bounds actual field types instead of generic parameters.

## Important APIs/data structures

`stable_hash_derive` and `stable_hash_no_context_derive` both delegate to `stable_hash_derive_with_mode`. `StableHashMode::Normal` uses `AddBounds::Generics`; `StableHashMode::NoContext` uses `AddBounds::Fields`.

`parse_attributes` recognizes `#[stable_hash(ignore)]` and `#[stable_hash(project(...))]`. `stable_hash_discriminant` hashes enum discriminants. `stable_hash_body` emits per-field hashing.

## Control flow

The derive adds bounds, emits an enum discriminant hash when needed, then matches over `self` and hashes every selected binding. Ignored fields are skipped. Projected fields hash `&binding.project` instead of the binding itself.

## Dependencies

The implementation depends on `synstructure`, `syn`, `quote`, and `proc_macro2`. Generated code depends on `rustc_data_structures::stable_hash::{StableHash, StableHashCtxt, StableHasher}`.

## Integration points

Stable hashing feeds incremental compilation, query keys, and metadata identity. The no-context mode is intended for interner-parametric types where fields use associated types but the interner itself should not require `StableHash`.

## Risks

Ignoring or projecting fields changes identity semantics and can invalidate incremental correctness if used incorrectly. Attribute parsing is permissive and panics only when a `stable_hash` attribute contains no recognized nested item. Union derives panic.

## Test/build signals

`cargo check -p rustc_macros` catches expansion issues. Incremental compilation tests and stable-hash-sensitive query tests are the meaningful behavioral signals.
