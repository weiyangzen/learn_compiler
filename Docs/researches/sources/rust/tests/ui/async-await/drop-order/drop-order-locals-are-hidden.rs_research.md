# Research: sources/rust/tests/ui/async-await/drop-order/drop-order-locals-are-hidden.rs

## Purpose
This Rust UI test exercises async drop order and cancellation behavior in `sources/rust/tests/ui/async-await/drop-order/drop-order-locals-are-hidden.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `foobar_async`, `baz_async`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop order and cancellation behavior.
- Harness directives shape compilation: `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 4 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 4: `assert_eq!(__arg1, (1, 2, 3)); //~ ERROR cannot find value `__arg1` in this scope [E0425]`
- line 3: `async fn foobar_async(x: u32, (a, _, _c): (u32, u32, u32), _: u32, _y: u32) {`
