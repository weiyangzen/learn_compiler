# Research: sources/rust/tests/ui/async-await/deep-futures-are-freeze.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/deep-futures-are-freeze.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`, `spawn`, `main0`, `main1`, `main2`, `main3`, `main4`, `main5`, `main6`, `main7`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![recursion_limit = "256"]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ ignore-backends: gcc`; `//@ build-pass`; `//@ compile-flags: -Copt-level=s -Clto=fat`; `//@ no-prefer-dynamic`; `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ ignore-backends: gcc`; `//@ build-pass`; `//@ compile-flags: -Copt-level=s -Clto=fat`; `//@ no-prefer-dynamic`; `//@ edition: 2021`
- Feature/attribute gates in source: `#![recursion_limit = "256"]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 17: `async fn main0() {`
- line 13: `fn spawn<F>(future: impl FnOnce() -> F) {`
- line 18: `main1().await;`
