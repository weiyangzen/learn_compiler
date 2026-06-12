# Research: sources/rust/tests/ui/async-await/auxiliary/issue-72470-lib.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/auxiliary/issue-72470-lib.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives. The filename ties it to regression coverage for Rust issue 72470.

## Important APIs and Data Structures
- Structs: `PollFn`, `AtomicWaker`, `Tx`, `Rx`, `Chan`, `Sema`, `UnboundedReceiver`
- Functions: `poll_fn`, `poll`, `run`, `raw_waker`, `waker_vtable`, `clone_arc_raw`, `wake_arc_raw`, `wake_by_ref_arc_raw`, `drop_arc_raw`, `new`
- Type aliases: `Output`
- Impl blocks: `impl <F> Unpin for PollFn<F>`; `impl <T, F> Future for PollFn<F> where F: FnMut(&mut Context<'_>) -> Poll<T>,`; `impl BasicScheduler`; `impl AtomicWaker`; `impl <T> Rx<T>`; `impl Sema`; `impl <T> UnboundedReceiver<T>`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.

## Dependencies
- Imports: `use std::future::Future;`, `use std::marker::PhantomData;`, `use std::pin::Pin;`, `use std::sync::atomic::AtomicUsize;`, `use std::sync::Arc;`, `use std::task::Poll::{Pending, Ready};`, `use std::task::Waker;`, `use std::task::{Context, Poll};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ compile-flags: -C opt-level=3`; `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, edition/feature gates.
- This is an auxiliary crate/source used by sibling UI tests rather than a standalone diagnostic target.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ compile-flags: -C opt-level=3`; `//@ edition:2018`
- The absence of explicit diagnostics suggests the build signal is successful compilation or auxiliary-crate usability.

## Source Cues
- line 172: `pub async fn recv(&mut self) -> Option<T> {`
- line 36: `type Output = T;`
- line 48: `impl BasicScheduler {`
- line 173: `poll_fn(|cx| self.chan.recv(cx)).await`
