# Research: sources/rust/tests/ui/async-await/async-await.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/async-await.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Bar`
- Structs: `Counter`, `WakeOnceThenComplete`, `Foo`
- Functions: `wake`, `wake_by_ref`, `wake_and_yield_once`, `poll`, `async_block`, `async_block_with_borrow_named_lifetime`, `async_nonmove_block`, `async_fn`, `generic_async_fn`, `async_fn_with_borrow`
- Type aliases: `Output`
- Macros: `test`, `test_with_borrow`
- Impl blocks: `impl ArcWake for Counter`; `impl Future for WakeOnceThenComplete`; `impl Foo`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::pin::Pin;`, `use std::future::Future;`, `use std::sync::{
    Arc,
    atomic::{self, AtomicUsize},
};`, `use std::task::{Context, Poll};`, `use arc_wake::ArcWake;`
- External crates: `arc_wake`
- Auxiliary builds named by directives: `arc_wake.rs`
- Crate attributes: `#![allow(unused)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ run-pass`; `//@ revisions: default nomiropt`; `//@[nomiropt]compile-flags: -Z mir-opt-level=0`; `//@ edition: 2018`; `//@ aux-build:arc_wake.rs`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ revisions: default nomiropt`; `//@[nomiropt]compile-flags: -Z mir-opt-level=0`; `//@ edition: 2018`; `//@ aux-build:arc_wake.rs`
- Feature/attribute gates in source: `#![allow(unused)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 52: `fn async_block(x: u8) -> impl Future<Output = u8> {`
- line 40: `type Output = ();`
- line 26: `impl ArcWake for Counter {`
- line 54: `wake_and_yield_once().await;`
