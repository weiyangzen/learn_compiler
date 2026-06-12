# Research: sources/rust/tests/ui/async-await/drop-track-field-assign-nonsend.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/drop-track-field-assign-nonsend.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `InfoResult`, `Agent`, `Element`
- Functions: `handle`, `send_element`, `parse`, `parse_info`, `assert_send`, `main`
- Impl blocks: `impl Agent`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Crate attributes: `#![allow(dead_code)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition:2021`
- Feature/attribute gates in source: `#![allow(dead_code)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 43: `//~^ ERROR cannot be sent between threads safely`
- line 16: `async fn handle(&mut self) {`
- line 15: `impl Agent {`
- line 20: `let _ = send_element(element).await;`
