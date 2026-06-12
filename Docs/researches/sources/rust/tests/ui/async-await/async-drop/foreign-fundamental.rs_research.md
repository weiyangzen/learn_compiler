# Research: sources/rust/tests/ui/async-await/async-drop/foreign-fundamental.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/foreign-fundamental.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Foo`
- Functions: `drop`, `main`
- Impl blocks: `impl AsyncDrop for &Foo`; `impl AsyncDrop for Pin<Foo>`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::AsyncDrop;`, `use std::pin::Pin;`
- Crate attributes: `#![feature(async_drop)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 2 `ERROR` annotations.
- Compile directives present: `//@ edition: 2018`
- Feature/attribute gates in source: `#![feature(async_drop)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 11: `//~^ ERROR the `AsyncDrop` trait may only be implemented for`
- line 3: `#![feature(async_drop)]`
- line 10: `impl AsyncDrop for &Foo {`
