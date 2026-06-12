# Research: sources/rust/tests/ui/async-await/await-sequence.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/await-sequence.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`, `nop`, `real_main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::collections::HashMap;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition:2021`; `//@ build-pass`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition:2021`; `//@ build-pass`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 10: `async fn nop() {}`
- line 13: `nop().await;`
