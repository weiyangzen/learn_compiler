# Research: sources/rust/tests/ui/async-await/async-drop/async-without-sync.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/async-without-sync.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `St`
- Functions: `foo`, `drop`
- Impl blocks: `impl AsyncDrop for St`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::AsyncDrop;`, `use std::pin::Pin;`
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`, `#![crate_type = "lib"]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2024`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2024`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`; `#![crate_type = "lib"]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 15: `impl AsyncDrop for St { //~ ERROR: `AsyncDrop` impl without `Drop` impl`
- line 2: `#![feature(async_drop)]`
- line 4: `#![crate_type = "lib"]`
