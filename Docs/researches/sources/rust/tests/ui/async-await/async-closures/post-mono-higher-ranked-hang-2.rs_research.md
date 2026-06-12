# Research: sources/rust/tests/ui/async-await/async-closures/post-mono-higher-ranked-hang-2.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/post-mono-higher-ranked-hang-2.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `recur`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::Future;`, `use std::ops::AsyncFn;`, `use std::pin::Pin;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`; `//@ build-fail`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, higher-ranked trait bounds, trait objects, impl Trait, pinning/futures polling, borrow checker interactions.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2021`; `//@ build-fail`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 14: `//~^ ERROR reached the recursion limit`
- line 11: `Box::pin(async move {`
- line 10: `fn recur<'l>(closure: &'l impl AsyncFn()) -> Pin<Box<dyn Future<Output = ()> + 'l>> {`
