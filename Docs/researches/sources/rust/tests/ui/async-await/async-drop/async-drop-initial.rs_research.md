# Research: sources/rust/tests/ui/async-await/async-drop/async-drop-initial.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/async-drop-initial.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `AsyncInt`, `SyncInt`, `SyncThenAsync`, `AsyncReference`, `Int`, `AsyncStruct`
- Enums: `AsyncEnum`
- Unions: `AsyncUnion`
- Functions: `test_async_drop`, `test_idempotency`, `main`, `drop`
- Impl blocks: `impl Drop for AsyncInt`; `impl AsyncDrop for AsyncInt`; `impl Drop for SyncInt`; `impl Drop for SyncThenAsync`; `impl Drop for AsyncReference<'_>`; `impl AsyncDrop for AsyncReference<'_>`; `impl Drop for AsyncStruct`; `impl AsyncDrop for AsyncStruct`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use core::future::{async_drop_in_place, AsyncDrop, Future};`, `use core::hint::black_box;`, `use core::mem::{self, ManuallyDrop};`, `use core::pin::{pin, Pin};`, `use core::task::{Context, Poll, Waker};`
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features, dead_code)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ run-pass`; `//@ check-run-results`; `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`; `//@ check-run-results`; `//@ edition: 2021`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features, dead_code)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 5: `// please consider modifying miri's async drop test at`
- line 31: `"sizes did not match for async destructor of type {}",`
- line 38: `fn test_idempotency<T>(mut x: Pin<&mut T>) -> impl Future<Output = ()> + '_`
- line 35: `test_idempotency(dtor).await;`
