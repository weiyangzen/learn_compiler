# Research: sources/rust/library/core/src/task/wake.rs

## Purpose

This file implements the core task wakeup primitives used by Rust futures: `RawWaker`, `RawWakerVTable`, `Waker`, `LocalWaker`, `Context`, and `ContextBuilder`. It is the lowest-level `core` abstraction connecting an executor-owned task representation to `Future::poll`, while keeping allocation-dependent safe `Wake` support outside `core`.

## Important APIs and Data Structures

- `RawWaker` stores an opaque `*const ()` data pointer and a `'static` `RawWakerVTable`.
- `RawWakerVTable` stores four unsafe function pointers: `clone`, `wake`, `wake_by_ref`, and `drop`.
- `Waker` is a transparent wrapper around `RawWaker`, marked `Send` and `Sync`, with `wake`, `wake_by_ref`, `will_wake`, `from_raw`, `new`, `noop`, `data`, `vtable`, and unstable `from_fn_ptr`.
- `LocalWaker` mirrors `Waker` but is explicitly `!Send` and `!Sync`, allowing non-atomic local executor state.
- `Context<'a>` carries references to a `Waker`, a `LocalWaker`, optional extension data as `AssertUnwindSafe<ExtData<'a>>`, and marker fields that force lifetime invariance and prevent `Send`/`Sync`.
- `ContextBuilder<'a>` constructs contexts with optional local waker and extension data.

## Control Flow

Construction starts from executor-provided raw parts through `RawWaker::new`, `Waker::new`, `Waker::from_raw`, `LocalWaker::new`, or `LocalWaker::from_raw`. Waking consumes or borrows the wrapper and dispatches to the vtable function stored in the raw waker. `wake` uses `ManuallyDrop` so that the wrapper's `Drop` implementation does not also call the vtable `drop` hook after the vtable `wake` hook consumes ownership.

Cloning delegates to the vtable `clone` hook. Dropping delegates to the vtable `drop` hook. `clone_from` compares `data` pointer and vtable address via `will_wake` to avoid unnecessary cloning when two wakers target the same task. `Context::from_waker` is a thin const path through `ContextBuilder::from_waker`, which transmutes a `&Waker` to a `&LocalWaker` because the two wrappers share representation and local use has weaker thread-safety requirements.

## Dependencies

The file depends on `core::any::Any` for context extension data, `PhantomData` for variance and auto-trait control, `ManuallyDrop` and `transmute` for representation-sensitive operations, `AssertUnwindSafe` for extension storage, and `fmt`/`ptr` for debug output and vtable identity comparison. Its safety model relies on `Future::poll` and `Poll` integration through documented APIs rather than direct imports.

## Integration Points

`Context` is the lang item named `Context`, so compiler and async lowering machinery can treat it as the canonical poll context type. `Waker` has the `rustc_diagnostic_item = "Waker"` marker. Executors integrate by constructing `RawWaker` values with correct vtables, while futures consume only `&mut Context`. `Waker::noop` and `LocalWaker::noop` are useful for tests and poll helpers that do not require wake notifications.

## Risks

The main risk is unsound `RawWakerVTable` implementation: incorrect reference counting, non-thread-safe state used through `Waker`, or mismatched `wake`/`drop` ownership can cause undefined behavior. `RawWakerVTable` equality is intentionally unreliable because function pointers can be duplicated or deduplicated; `will_wake` avoids that by using vtable address identity but remains best-effort. The `transmute` between `Waker` and `LocalWaker` depends on transparent layout consistency. Context extension data is unstable and explicitly noted as awkward for unwind safety.

## Test and Build Signals

The code is heavily controlled by stability attributes and const-stability gates, so successful `core` builds and rustdoc compile tests are important signals. Behavioral coverage is expected from core task/future tests in `coretests` and downstream async executor tests. Focus areas for tests are vtable call counts, `wake` not double-dropping, `clone_from` optimization, no-op waker const usability, and the `LocalWaker` non-`Send`/`Sync` contract.
