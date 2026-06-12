# Research: sources/rust/tests/ui/async-await/async-closures/by-move-body-inlined-attrs.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/by-move-body-inlined-attrs.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `call_once`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::pin;`, `use std::task::{Context, Waker};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ check-pass`; `//@ compile-flags: -Zinline-mir -Zvalidate-mir`; `//@ edition: 2024`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ check-pass`; `//@ compile-flags: -Zinline-mir -Zvalidate-mir`; `//@ edition: 2024`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 14: `let x = async || {};`
- line 17: `// This gives us a future whose type is the "FnOnce" flavor of the async closure's`
- line 11: `fn call_once<T>(f: impl FnOnce() -> T) -> T { f() }`
