# Research: sources/rust/tests/ui/async-await/async-fn/wrong-trait.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/wrong-trait.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Foo`
- Functions: `test`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Crate attributes: `#![feature(async_trait_bounds)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, impl Trait, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`
- Feature/attribute gates in source: `#![feature(async_trait_bounds)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 8: `//~^ ERROR `async` bound modifier only allowed on `Fn`/`FnMut`/`FnOnce` traits`
- line 3: `#![feature(async_trait_bounds)]`
- line 7: `fn test(x: impl async Foo) {}`
