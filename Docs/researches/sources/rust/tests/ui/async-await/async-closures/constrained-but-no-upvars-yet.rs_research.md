# Research: sources/rust/tests/ui/async-await/async-closures/constrained-but-no-upvars-yet.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/constrained-but-no-upvars-yet.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `constrain`, `call_once`, `async_call_once`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`; `//@ build-pass`; `//@ revisions: current next`; `//@ ignore-compare-mode-next-solver (explicit revisions)`; `//@[next] compile-flags: -Znext-solver`
- Relevant language/compiler subsystems: async/await syntax, async closures, impl Trait, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition: 2021`; `//@ build-pass`; `//@ revisions: current next`; `//@ ignore-compare-mode-next-solver (explicit revisions)`; `//@[next] compile-flags: -Znext-solver`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 15: `async fn async_call_once<T>(f: impl AsyncFnOnce() -> T) -> T {`
- line 11: `fn call_once<T>(f: impl FnOnce() -> T) -> T {`
- line 16: `f().await`
