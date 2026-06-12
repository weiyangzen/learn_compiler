# Research: sources/rust/tests/ui/async-await/async-fn/impl-header.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/impl-header.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `F`
- Functions: `main`
- Impl blocks: `impl async Fn<()> for F`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 5 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 6: `//~^ ERROR `async` trait implementations are unsupported`
- line 5: `impl async Fn<()> for F {}`
- line 7: `//~| ERROR the precise format of `Fn`-family traits' type parameters is subject to change`
