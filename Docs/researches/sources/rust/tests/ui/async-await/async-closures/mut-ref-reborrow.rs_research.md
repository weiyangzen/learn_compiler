# Research: sources/rust/tests/ui/async-await/async-closures/mut-ref-reborrow.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/mut-ref-reborrow.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `call_once`, `async_closure`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ run-pass`; `//@ check-run-results`; `//@ revisions: e2021 e2018`; `//@[e2018] edition:2018`; `//@[e2021] edition:2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, borrow checker interactions, macros.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ run-pass`; `//@ check-run-results`; `//@ revisions: e2021 e2018`; `//@[e2018] edition:2018`; `//@[e2021] edition:2021`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 10: `async fn call_once(f: impl AsyncFnOnce()) { f().await; }`
