# Research: sources/rust/tests/ui/async-await/clone-suggestion.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/clone-suggestion.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `SharedFuture`
- Functions: `poll`, `foo`, `main`
- Type aliases: `Output`
- Impl blocks: `impl Future for SharedFuture`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::Pin;`, `use std::task::{Context, Poll};`
- Crate attributes: `#![allow(unused)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`; `//@ run-rustfix`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2021`; `//@ run-rustfix`
- Feature/attribute gates in source: `#![allow(unused)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 25: `//~^ ERROR use of moved value`
- line 21: `async fn foo() {`
- line 14: `type Output = ();`
- line 13: `impl Future for SharedFuture {`
- line 23: `f.await;`
