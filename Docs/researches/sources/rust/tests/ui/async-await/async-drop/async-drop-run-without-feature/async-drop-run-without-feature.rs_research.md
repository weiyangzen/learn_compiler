# Research: sources/rust/tests/ui/async-await/async-drop/async-drop-run-without-feature/async-drop-run-without-feature.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/async-drop-run-without-feature/async-drop-run-without-feature.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::{ //~ WARN found async drop types in dependency
    pin::pin,
    task::{Context, Waker},
};`
- External crates: `async_drop_crate_dep`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2024`; `//@ run-pass`; `//@ compile-flags: -Z mir-opt-level=0`; `//@ aux-crate: async_drop_crate_dep=async-drop-crate-dep.rs`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `WARN` annotations.
- Compile directives present: `//@ edition: 2024`; `//@ run-pass`; `//@ compile-flags: -Z mir-opt-level=0`; `//@ aux-crate: async_drop_crate_dep=async-drop-crate-dep.rs`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 4: `//@ aux-crate: async_drop_crate_dep=async-drop-crate-dep.rs`
- line 15: `let future = pin!(async { async_drop_crate_dep::run().await });`
