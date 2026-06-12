# Research: sources/rust/tests/ui/async-await/async-fn/dyn-in-return-type.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/dyn-in-return-type.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `T`
- Functions: `f`, `main`
- Impl blocks: `impl T for ()`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ edition:2024`; `//@ run-rustfix`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, trait objects, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 3 `ERROR` annotations, 6 `HELP` annotations.
- Compile directives present: `//@ edition:2024`; `//@ run-rustfix`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 5: `//~^ ERROR return type cannot be a trait object without pointer indirection`
- line 4: `async fn f() -> dyn core::fmt::Debug {`
- line 6: `//~| HELP consider returning an `impl Trait` instead of a `dyn Trait``
