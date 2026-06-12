# Research: sources/rust/tests/ui/async-await/async-closures/precise-captures.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/precise-captures.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Drop`, `S`
- Functions: `call_once`, `infer_fnonce`, `drop`, `async_main`, `main`
- Macros: `call`, `guidance`
- Impl blocks: `impl std::ops::Drop for Drop`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`
- Crate attributes: `#![allow(unused_mut)]`, `#![allow(unused_assignments)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ run-pass`; `//@ check-run-results`; `//@ revisions: call call_once force_once`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ run-pass`; `//@ check-run-results`; `//@ revisions: call call_once force_once`
- Feature/attribute gates in source: `#![allow(unused_mut)]`; `#![allow(unused_assignments)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 23: `async fn call_once(f: impl AsyncFnOnce()) {`
- line 24: `f().await`
