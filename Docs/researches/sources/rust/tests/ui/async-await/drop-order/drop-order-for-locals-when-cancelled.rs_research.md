# Research: sources/rust/tests/ui/async-await/drop-order/drop-order-for-locals-when-cancelled.rs

## Purpose
This Rust UI test exercises async drop order and cancellation behavior in `sources/rust/tests/ui/async-await/drop-order/drop-order-for-locals-when-cancelled.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `EmptyWaker`, `D`, `NeverReady`
- Enums: `DropOrder`
- Functions: `wake`, `drop`, `poll`, `simple_variable_declaration_async`, `simple_variable_declaration_sync`, `varable_completely_contained_within_block_async`, `varable_completely_contained_within_block_sync`, `variables_moved_into_separate_blocks_async`, `variables_moved_into_separate_blocks_sync`, `variables_moved_into_same_block_async`
- Type aliases: `DropOrderListPtr`, `Output`
- Impl blocks: `impl ArcWake for EmptyWaker`; `impl Drop for D`; `impl Future for NeverReady`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use arc_wake::ArcWake;`, `use std::cell::RefCell;`, `use std::future::Future;`, `use std::pin::Pin;`, `use std::rc::Rc;`, `use std::sync::Arc;`, `use std::task::{Context, Poll};`
- External crates: `arc_wake`
- Auxiliary builds named by directives: `arc_wake.rs`
- Crate attributes: `#![deny(dead_code)]`, `#![allow(unused_variables)]`, `#![allow(unused_must_use)]`, `#![allow(path_statements)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop order and cancellation behavior.
- Harness directives shape compilation: `//@ aux-build:arc_wake.rs`; `//@ edition:2018`; `//@ run-pass`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:arc_wake.rs`; `//@ edition:2018`; `//@ run-pass`
- Feature/attribute gates in source: `#![deny(dead_code)]`; `#![allow(unused_variables)]`; `#![allow(unused_must_use)]`; `#![allow(path_statements)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 10: `// Test that the drop order for locals in a fn and async fn matches up.`
- line 33: `type DropOrderListPtr = Rc<RefCell<Vec<DropOrder>>>;`
- line 23: `impl ArcWake for EmptyWaker {`
- line 56: `NeverReady.await;`
