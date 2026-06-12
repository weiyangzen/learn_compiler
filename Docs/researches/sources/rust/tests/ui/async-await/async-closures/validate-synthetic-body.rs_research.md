# Research: sources/rust/tests/ui/async-await/async-closures/validate-synthetic-body.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/validate-synthetic-body.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `test`, `orchestrate_simple_crud`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ check-pass`; `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ check-pass`; `//@ edition: 2021`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 5: `// the by-move coroutine body for an async closure.`
- line 9: `async fn test<Fut: Future>(operation: impl Fn() -> Fut) {`
- line 10: `operation().await;`
