# Research: sources/rust/tests/ui/async-await/async-closures/higher-ranked-return.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/higher-ranked-return.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.

## Dependencies
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ known-bug: unknown`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ known-bug: unknown`
- The absence of explicit diagnostics suggests the build signal is successful compilation or auxiliary-crate usability.

## Source Cues
- line 10: `block_on::block_on(async {`
- line 14: `let s = x("hello!").await;`
