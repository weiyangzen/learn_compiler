# Research: sources/rust/tests/ui/async-await/async-closures/brand.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/brand.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `S`, `B`
- Functions: `q`, `main`
- Impl blocks: `impl S`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`, `use std::marker::PhantomData;`
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ build-pass`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ build-pass`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 14: `async fn q<F: AsyncFn(B<'_>)>(self, f: F) {`
- line 13: `impl S {`
- line 15: `f(B(PhantomData)).await;`
