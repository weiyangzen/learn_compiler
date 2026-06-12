# Research: sources/rust/library/coretests/tests/task.rs

## Purpose

This file verifies a small const-compatibility surface for `core::task`. It checks that `Poll` state inspection can be used in constant evaluation and that a `Waker` can be built from a const `RawWaker`/`RawWakerVTable` setup and invoked by reference.

## Important APIs and Data Structures

- `core::task::Poll<T>`: exercised through `Poll::Pending`, `is_ready`, and `is_pending`.
- `core::task::RawWakerVTable`: created with const-compatible clone, wake, wake-by-ref, and drop callbacks.
- `core::task::RawWaker`: created from a data pointer and vtable.
- `core::task::Waker`: constructed through unsafe `Waker::from_raw` and used through `wake_by_ref`.

## Control Flow

- `poll_const` defines a const `Poll<usize>` as `Pending`, evaluates `is_ready` and `is_pending` into const booleans, then asserts the expected runtime values.
- `waker_const` defines a const vtable whose clone callback returns the same void raw waker and whose wake/drop callbacks are no-ops. It then defines a const raw waker, creates a static `Waker` with `unsafe { Waker::from_raw(...) }`, and calls `wake_by_ref`.

## Dependencies

- Imports only `core::task::{Poll, RawWaker, RawWakerVTable, Waker}`.
- Relies on the Rust test harness via `#[test]`.
- Does not depend on local helper modules or generated test data.

## Integration Points

- Guards the const-stability expectations of task APIs used by async runtimes and executor implementations.
- The raw waker test is a focused integration point between low-level raw task wake primitives and the safe `Waker` wrapper.
- Because the `Waker` is static, this test also exercises that the raw-waker construction path can support static initialization patterns.

## Risks

- `Waker::from_raw` is unsafe; correctness depends on the vtable functions satisfying the raw-waker contract. This test intentionally uses a no-op/static setup, so it does not validate ownership, reference counting, or real executor wake behavior.
- The raw data pointer is `&()`, so bugs involving nontrivial raw waker data lifetimes or deallocation would not be detected.
- The file only tests `Poll::Pending`; `Poll::Ready` const behavior is not covered here.

## Test and Build Signals

- Passing `poll_const` signals that `Poll::is_ready` and `Poll::is_pending` remain const-callable and return correct values for `Pending`.
- Passing `waker_const` signals that const raw-waker table construction, static `Waker` creation, and no-op `wake_by_ref` remain accepted by the compiler and do not fail at runtime.
- The file is suitable for ordinary coretests execution; it has no `#[should_panic]`, cfg, platform gate, or external fixture.
