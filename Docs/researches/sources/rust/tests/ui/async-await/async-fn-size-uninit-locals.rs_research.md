# Research: sources/rust/tests/ui/async-await/async-fn-size-uninit-locals.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn-size-uninit-locals.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Big`, `Joiner`
- Functions: `new`, `drop`, `poll`, `noop`, `fut`, `single`, `single_with_noop`, `joined`, `joined_with_noop`, `join_retval`
- Type aliases: `Output`
- Impl blocks: `impl Big`; `impl Drop for Big`; `impl Future for Joiner`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::Pin;`, `use std::task::{Context, Poll};`
- Crate attributes: `#![allow(unused_variables, unused_assignments)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ ignore-emscripten (sizes don't match)`; `//@ needs-unwind Size of Futures change on panic=abort`; `//@ run-pass`; `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ ignore-emscripten (sizes don't match)`; `//@ needs-unwind Size of Futures change on panic=abort`; `//@ run-pass`; `//@ edition:2018`
- Feature/attribute gates in source: `#![allow(unused_variables, unused_assignments)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 1: `// Test that we don't store uninitialized locals in futures from `async fn`.`
- line 40: `type Output = ();`
- line 22: `impl Big {`
- line 52: `fut().await;`
