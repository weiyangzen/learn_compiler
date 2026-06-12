# Research: sources/rust/tests/ui/async-await/async-closure.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/async-closure.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Counter`, `WakeOnceThenComplete`
- Functions: `wake`, `wake_by_ref`, `wake_and_yield_once`, `poll`, `async_closure`, `async_closure_in_unsafe_block`, `unsafe_async_fn`, `unsafe_fn`, `test_future_yields_once_then_returns`, `main`
- Type aliases: `Output`
- Macros: `test`
- Impl blocks: `impl ArcWake for Counter`; `impl Future for WakeOnceThenComplete`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::pin::Pin;`, `use std::future::Future;`, `use std::sync::{
    Arc,
    atomic::{self, AtomicUsize},
};`, `use std::task::{Context, Poll};`, `use arc_wake::ArcWake;`
- External crates: `arc_wake`
- Auxiliary builds named by directives: `arc_wake.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ run-pass`; `//@ revisions: default nomiropt`; `//@[nomiropt]compile-flags: -Z mir-opt-level=0`; `//@ edition:2018`; `//@ aux-build:arc_wake.rs`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ revisions: default nomiropt`; `//@[nomiropt]compile-flags: -Z mir-opt-level=0`; `//@ edition:2018`; `//@ aux-build:arc_wake.rs`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 50: `fn async_closure(x: u8) -> impl Future<Output = u8> {`
- line 38: `type Output = ();`
- line 24: `impl ArcWake for Counter {`
- line 52: `wake_and_yield_once().await;`
