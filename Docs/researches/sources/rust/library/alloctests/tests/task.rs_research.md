# Research: sources/rust/library/alloctests/tests/task.rs

## Purpose

This file verifies that cloned task wakers created from allocation-backed wake implementations are considered equivalent by `will_wake`. It covers both thread-safe `Waker` from `Arc<dyn Wake>` and local `LocalWaker` from `Rc<dyn LocalWake>`.

## Important APIs/data structures

- `Wake` is implemented for a local no-op type with `fn wake(self: Arc<Self>) {}`.
- `LocalWake` is implemented for a local no-op type with `fn wake(self: Rc<Self>) {}`.
- `Waker::from(Arc::new(NoopWaker))` and `LocalWaker::from(Rc::new(NoopWaker))` construct the wakers under test.
- `will_wake` is asserted in both directions between each original waker and its clone.

## Control flow

Each test defines its own `NoopWaker`, creates one waker, clones it, and asserts that original and clone report that they will wake the same task. There is no asynchronous executor; the tests only inspect waker identity/equivalence.

## Dependencies

The file depends on `alloc::rc::Rc`, `alloc::sync::Arc`, `alloc::task::{LocalWake, Wake}`, and `core::task::{LocalWaker, Waker}`.

## Integration points

The tests integrate allocation-backed wake traits with core task waker types. They are regression-style tests for the conversion from `Arc`/`Rc` wake handles into `Waker`/`LocalWaker` and for clone-preserved wake identity.

## Risks

The comments note that `will_wake` does not guarantee this test must succeed in all environments, and the tests can fail under Miri. They therefore should not be treated as a semantic proof of all waker equivalence behavior, only as a check for the current allocation-backed clone path.

## Test/build signals

Both functions are `#[test]` and are marked `#[cfg_attr(miri, ignore)]`. Passing tests indicate clone identity is preserved for the current `Arc<Wake>` and `Rc<LocalWake>` waker construction paths on non-Miri targets.
