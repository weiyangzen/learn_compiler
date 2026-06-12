# Research: sources/rust/tests/ui/async-await/async-closures/kind-due-to-arg-with-box-wrap.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/kind-due-to-arg-with-box-wrap.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Test`
- Functions: `an_async_fn`, `uses_takes_asyncfn`, `takes_asyncfn`, `main`
- Impl blocks: `impl Test`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2024`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, higher-ranked trait bounds, impl Trait, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2024`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 14: `//~^ ERROR expected a closure that implements the `AsyncFn` trait, but this closure only implements `AsyncFnMut``
- line 8: `async fn an_async_fn(&mut self) {`
- line 7: `impl Test {`
- line 13: `takes_asyncfn(Box::new(async || self.an_async_fn().await));`
