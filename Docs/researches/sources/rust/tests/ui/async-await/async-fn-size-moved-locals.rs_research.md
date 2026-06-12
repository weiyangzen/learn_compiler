# Research: sources/rust/tests/ui/async-await/async-fn-size-moved-locals.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn-size-moved-locals.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `BigFut`, `Joiner`
- Functions: `new`, `drop`, `poll`, `noop`, `single`, `single_with_noop`, `joined`, `joined_with_noop`, `mixed_sizes`, `main`
- Type aliases: `Output`
- Impl blocks: `impl BigFut`; `impl Drop for BigFut`; `impl Future for BigFut`; `impl Future for Joiner`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::Pin;`, `use std::task::{Context, Poll};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ needs-unwind Size of Futures change on panic=abort`; `//@ run-pass`; `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ needs-unwind Size of Futures change on panic=abort`; `//@ run-pass`; `//@ edition:2018`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 57: `async fn single() {`
- line 33: `type Output = ();`
- line 22: `impl BigFut {`
- line 1: `// Test that we don't duplicate storage for futures moved around in .await, and`
