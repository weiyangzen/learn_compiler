# Research: sources/rust/tests/ui/async-await/async-drop/ex-ice1.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/ex-ice1.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use core::pin::{pin, Pin};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, pinning/futures polling, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 2 `ERROR` annotations.
- Compile directives present: `//@ edition: 2021`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 9: `let async_drop_fut = pin!(core::future::async_drop(async {})); //~ ERROR: expected function, found module `core::future::async_drop``
- line 2: `//! Fixed when re-work async drop to shim drop glue coroutine scheme.`
- line 11: `(async_drop_fut).await;`
