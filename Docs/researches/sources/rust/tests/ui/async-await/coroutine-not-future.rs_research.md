# Research: sources/rust/tests/ui/async-await/coroutine-not-future.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/coroutine-not-future.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `async_fn`, `returns_async_block`, `returns_coroutine`, `takes_future`, `takes_coroutine`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::Future;`, `use std::ops::Coroutine;`
- Crate attributes: `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition:2018`; `//@compile-flags: --diagnostic-width=300`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 5 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`; `//@compile-flags: --diagnostic-width=300`
- Feature/attribute gates in source: `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 37: `//~^ ERROR the trait bound`
- line 8: `async fn async_fn() {}`
- line 9: `fn returns_async_block() -> impl Future<Output = ()> {`
