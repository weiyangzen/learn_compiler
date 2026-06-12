# Research: sources/rust/tests/ui/async-await/async-gen-move-suggestion.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/async-gen-move-suggestion.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `moved`, `check_with_whitespace_chars`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::async_iter::AsyncIterator;`
- Crate attributes: `#![feature(coroutines)]`, `#![feature(gen_blocks)]`, `#![feature(async_iterator)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ run-rustfix`; `//@ edition:2024`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, higher-ranked trait bounds, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 2 `ERROR` annotations.
- Compile directives present: `//@ run-rustfix`; `//@ edition:2024`
- Feature/attribute gates in source: `#![feature(coroutines)]`; `#![feature(gen_blocks)]`; `#![feature(async_iterator)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 17: `async gen { //~ ERROR`
- line 9: `#![feature(async_iterator)]`
- line 14: `fn moved() -> impl AsyncIterator<Item = u32> {`
