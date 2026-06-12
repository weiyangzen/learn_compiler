# Research: sources/rust/tests/ui/type-alias-impl-trait/nested_impl_trait_in_assoc_ty.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, async lowering, trait objects. Top-level comments frame the case as: `! This test checks that we do not walk types in async blocks for`; `! determining the opaque types that appear in a signature. async blocks,`; `! all other coroutines and closures are always private and not part of`.

## Important APIs/Data Structures
- Important declarations include `struct MemtableLocalStateStore` at line 14; `impl LocalStateStore` at line 18; `type IterStream` at line 19; `fn iter` at line 21; `trait LocalStateStore` at line 26; `type IterStream` at line 27; `fn iter` at line 31; `struct MemTable` at line 34; `impl MemTable` at line 36; `fn iter` at line 37; `fn main` at line 44.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::future::Future`; feature gates `impl_trait_in_assoc_type`; UI-test directives `@ edition: 2021`, `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ edition: 2021`; `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
