# Research: sources/rust/tests/ui/async-await/drop-order/drop-order-for-async-fn-parameters.rs

## Purpose
This Rust UI test exercises async drop order and cancellation behavior in `sources/rust/tests/ui/async-await/drop-order/drop-order-for-async-fn-parameters.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `EmptyWaker`, `D`, `Foo`, `Bar`
- Enums: `DropOrder`
- Functions: `wake`, `drop`, `foo_async`, `foo_sync`, `bar_async`, `bar_sync`, `baz_async`, `baz_sync`, `foobar_async`, `foobar_sync`
- Type aliases: `DropOrderListPtr`
- Impl blocks: `impl ArcWake for EmptyWaker`; `impl Drop for D`; `impl Foo`; `impl <'a> Bar<'a>`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use arc_wake::ArcWake;`, `use std::cell::RefCell;`, `use std::future::Future;`, `use std::marker::PhantomData;`, `use std::sync::Arc;`, `use std::rc::Rc;`, `use std::task::Context;`
- External crates: `arc_wake`
- Auxiliary builds named by directives: `arc_wake.rs`
- Crate attributes: `#![allow(unused_variables)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop order and cancellation behavior.
- Harness directives shape compilation: `//@ aux-build:arc_wake.rs`; `//@ edition:2018`; `//@ run-pass`; `//@ revisions: default nomiropt`; `//@[nomiropt]compile-flags: -Z mir-opt-level=0`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:arc_wake.rs`; `//@ edition:2018`; `//@ run-pass`; `//@ revisions: default nomiropt`; `//@[nomiropt]compile-flags: -Z mir-opt-level=0`
- Feature/attribute gates in source: `#![allow(unused_variables)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 10: `// Test that the drop order for parameters in a fn and async fn matches up. Also test that`
- line 36: `type DropOrderListPtr = Rc<RefCell<Vec<DropOrder>>>;`
- line 26: `impl ArcWake for EmptyWaker {`
