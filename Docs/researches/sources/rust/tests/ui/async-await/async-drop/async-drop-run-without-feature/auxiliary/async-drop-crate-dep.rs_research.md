# Research: sources/rust/tests/ui/async-await/async-drop/async-drop-run-without-feature/auxiliary/async-drop-crate-dep.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/async-drop-run-without-feature/auxiliary/async-drop-crate-dep.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `St`
- Functions: `run`, `drop`, `nothing`
- Impl blocks: `impl Drop for St`; `impl AsyncDrop for St`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.

## Dependencies
- Imports: `use std::future::AsyncDrop;`, `use std::pin::Pin;`
- Crate attributes: `#![feature(async_drop)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2024`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, edition/feature gates.
- This is an auxiliary crate/source used by sibling UI tests rather than a standalone diagnostic target.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition: 2024`
- Feature/attribute gates in source: `#![feature(async_drop)]`
- The absence of explicit diagnostics suggests the build signal is successful compilation or auxiliary-crate usability.

## Source Cues
- line 2: `#![feature(async_drop)]`
- line 12: `impl Drop for St {`
- line 19: `nothing().await;`
