# Research: sources/rust/tests/ui/async-await/async-drop/live-dead-storage4.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/live-dead-storage4.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `SimpleWaker`
- Functions: `main`, `baz`, `bar`, `block_on`, `simple_waker`, `wake`
- Impl blocks: `impl Wake for SimpleWaker`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::mem::ManuallyDrop;`, `use std::{
    future::{async_drop_in_place, Future},
    pin::{pin, Pin},
    sync::{mpsc, Arc},
    task::{Context, Poll, Wake, Waker},
};`
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`, `#![allow(non_snake_case)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ compile-flags: -Zmir-enable-passes=+Inline -Zvalidate-mir -Zlint-mir --crate-type lib`; `//@ edition:2024`; `//@ check-pass`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ compile-flags: -Zmir-enable-passes=+Inline -Zvalidate-mir -Zlint-mir --crate-type lib`; `//@ edition:2024`; `//@ check-pass`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`; `#![allow(non_snake_case)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 6: `#![feature(async_drop)]`
- line 2: `//@ compile-flags: -Zmir-enable-passes=+Inline -Zvalidate-mir -Zlint-mir --crate-type lib`
- line 51: `impl Wake for SimpleWaker {`
- line 22: `baz(1).await`
