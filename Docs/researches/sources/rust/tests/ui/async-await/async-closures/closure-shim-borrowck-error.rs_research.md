# Research: sources/rust/tests/ui/async-await/async-closures/closure-shim-borrowck-error.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/closure-shim-borrowck-error.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Ty`
- Functions: `main`, `needs_fn_mut`, `hello`
- Impl blocks: `impl Ty`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ compile-flags: -Zvalidate-mir --crate-type=lib -Copt-level=3`; `//@ edition: 2018`
- Relevant language/compiler subsystems: async/await syntax, async closures, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ compile-flags: -Zvalidate-mir --crate-type=lib -Copt-level=3`; `//@ edition: 2018`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 12: `//~^ ERROR cannot move out of `x``
- line 11: `needs_fn_mut(async || {`
- line 6: `fn needs_fn_mut<T>(mut x: impl FnMut() -> T) {`
