# Research: sources/rust/tests/ui/async-await/async-fn-size.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn-size.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Counter`, `WakeOnceThenComplete`
- Functions: `wake`, `wake_by_ref`, `poll`, `wait`, `base`, `await1_level1`, `await2_level1`, `await3_level1`, `await3_level2`, `await3_level3`
- Type aliases: `Output`
- Impl blocks: `impl ArcWake for Counter`; `impl Future for WakeOnceThenComplete`

## Control Flow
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
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ run-pass`; `//@ aux-build:arc_wake.rs`; `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ aux-build:arc_wake.rs`; `//@ edition:2018`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 59: `async fn await1_level1() -> u8 {`
- line 32: `type Output = u8;`
- line 20: `impl ArcWake for Counter {`
