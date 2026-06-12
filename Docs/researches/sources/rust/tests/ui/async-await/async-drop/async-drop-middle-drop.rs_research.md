# Research: sources/rust/tests/ui/async-await/async-drop/async-drop-middle-drop.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/async-drop-middle-drop.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Foo`, `MiddleFuture`, `SimpleWaker`
- Functions: `new`, `drop`, `main`, `poll`, `bar`, `block_on_and_drop_in_the_middle`, `simple_waker`, `wake`
- Type aliases: `Output`
- Impl blocks: `impl Foo`; `impl Drop for Foo`; `impl AsyncDrop for Foo`; `impl Future for MiddleFuture`; `impl Wake for SimpleWaker`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::mem::ManuallyDrop;`, `use std::{
    future::{Future, async_drop_in_place, AsyncDrop},
    pin::{pin, Pin},
    sync::{mpsc, Arc},
    task::{Context, Poll, Wake, Waker},
};`
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ run-pass`; `//@ check-run-results`; `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ check-run-results`; `//@ edition: 2021`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 3: `// Test async drop of coroutine `bar` (with internal async drop),`
- line 55: `type Output = ();`
- line 24: `impl Foo {`
- line 71: `middle.await; // Hanging `bar` future before Foo drop`
