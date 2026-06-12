# Research: sources/rust/tests/ui/async-await/async-drop/dependency-dropped.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/dependency-dropped.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `asyncdrop`, `block_on`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use async_drop_dep::MongoDrop;`, `use std::pin::pin;`, `use std::task::{Context, Poll, Waker};`, `use std::future::Future;`
- External crates: `async_drop_dep`
- Auxiliary builds named by directives: `async-drop-dep.rs`
- Crate attributes: `#![cfg_attr(with_feature, feature(async_drop))]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ run-pass`; `//@ check-run-results`; `//@ revisions: with_feature without_feature`; `//@ aux-build:async-drop-dep.rs`; `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ check-run-results`; `//@ revisions: with_feature without_feature`; `//@ aux-build:async-drop-dep.rs`; `//@ edition:2021`
- Feature/attribute gates in source: `#![cfg_attr(with_feature, feature(async_drop))]`; `#![allow(incomplete_features)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 4: `//@ aux-build:async-drop-dep.rs`
- line 23: `pub fn block_on<T>(fut: impl Future<Output = T>) -> T {`
- line 20: `let _ = MongoDrop::new().await;`
