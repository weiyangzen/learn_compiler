# Research: sources/rust/tests/ui/async-await/async-closures/suggest-async-block-issue-140265.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/suggest-async-block-issue-140265.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives. The filename ties it to regression coverage for Rust issue 140265.

## Important APIs and Data Structures
- Functions: `takes_future`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::Future;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition:2024`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, pinning/futures polling, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 3 `ERROR` annotations.
- Compile directives present: `//@ edition:2024`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 11: `//~^ ERROR is not a future`
- line 2: `// Test that we suggest using `async {}` block instead of `async || {}` closure if possible`
- line 6: `fn takes_future(_fut: impl Future<Output = ()>) {}`
