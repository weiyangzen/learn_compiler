# Research: sources/rust/tests/ui/async-await/async-closures/auxiliary/block-on.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/auxiliary/block-on.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `block_on`

## Control Flow
- The file is a compact UI scenario where item collection, type checking, and any annotated diagnostics form the observable flow.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::pin;`, `use std::task::*;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`
- Relevant language/compiler subsystems: associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.
- This is an auxiliary crate/source used by sibling UI tests rather than a standalone diagnostic target.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition: 2021`
- The absence of explicit diagnostics suggests the build signal is successful compilation or auxiliary-crate usability.

## Source Cues
- line 7: `pub fn block_on<T>(fut: impl Future<Output = T>) -> T {`
