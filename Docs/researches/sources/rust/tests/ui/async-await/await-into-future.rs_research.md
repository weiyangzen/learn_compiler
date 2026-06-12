# Research: sources/rust/tests/ui/async-await/await-into-future.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/await-into-future.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `AwaitMe`
- Functions: `into_future`, `me`, `run`, `main`
- Type aliases: `Output`, `IntoFuture`
- Impl blocks: `impl IntoFuture for AwaitMe`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::{future::{Future, IntoFuture}, pin::Pin};`
- External crates: `issue_72470_lib`
- Auxiliary builds named by directives: `issue-72470-lib.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ run-pass`; `//@ aux-build: issue-72470-lib.rs`; `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, trait objects, impl Trait, pinning/futures polling, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ aux-build: issue-72470-lib.rs`; `//@ edition:2021`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 18: `async fn me() -> i32 {`
- line 10: `type Output = i32;`
- line 9: `impl IntoFuture for AwaitMe {`
- line 23: `assert_eq!(AwaitMe.await, 41);`
