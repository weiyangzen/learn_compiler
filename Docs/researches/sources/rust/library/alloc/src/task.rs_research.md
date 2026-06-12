# Research: sources/rust/library/alloc/src/task.rs

## Purpose

`task.rs` provides allocation-backed task wake traits and adapters. It turns `Arc<W: Wake>` into thread-safe `Waker`/`RawWaker` values, and unstable `Rc<W: LocalWake>` into `LocalWaker`/`RawWaker` values for single-threaded executors.

## Important APIs/Data Structures

- `Wake` is a stable trait, gated by `target_has_atomic = "ptr"`, with `wake(self: Arc<Self>)` and default `wake_by_ref(&Arc<Self>)`.
- `LocalWake` is an unstable analogous trait using `Rc<Self>` and producing `LocalWaker`.
- `impl From<Arc<W>> for Waker` and `impl From<Arc<W>> for RawWaker` construct thread-safe wakers without an extra allocation.
- `impl From<Rc<W>> for LocalWaker` and `impl From<Rc<W>> for RawWaker` construct local wakers.
- `waker_fn` and `local_waker_fn` wrap closures in small local structs implementing `Wake`/`LocalWake`.
- Private `raw_waker` and `local_raw_waker` build `RawWakerVTable` entries for clone, wake by value, wake by reference, and drop.

## Control Flow

For `Arc`-backed wakers, conversion consumes the `Arc`, stores `Arc::into_raw(waker)` as the `RawWaker` data pointer, and installs a vtable. Cloning increments the strong count with `Arc::increment_strong_count` and returns a new raw waker over the same pointer. `wake` reconstructs the `Arc` with `Arc::from_raw` and passes ownership into `Wake::wake`. `wake_by_ref` reconstructs the `Arc` inside `ManuallyDrop`, calls `Wake::wake_by_ref`, and avoids decrementing the count. `drop_waker` decrements the strong count.

The `Rc` local path mirrors the same ownership choreography with `Rc::into_raw`, `Rc::increment_strong_count`, `Rc::from_raw`, and `Rc::decrement_strong_count`, producing a `LocalWaker`.

`waker_fn` and `local_waker_fn` allocate a wrapper object containing the closure, then rely on the same conversion paths.

## Dependencies

- `core::task::{Waker, LocalWaker, RawWaker, RawWakerVTable}` defines the runtime waker ABI.
- `core::mem::ManuallyDrop` prevents by-reference wake operations from consuming the ref-counted pointer.
- `crate::sync::Arc` is used for thread-safe wakers when pointer atomics are available.
- `crate::rc::Rc` backs local wakers that do not require atomic reference counts.

## Integration Points

- Executors implement `Wake` or `LocalWake` to supply safe wake behavior without manually writing a `RawWakerVTable`.
- Futures receive the resulting `Waker` or `LocalWaker` through `Context`/`ContextBuilder`.
- `sync.rs` raw strong-count APIs are directly exercised by `raw_waker`.
- The `#[inline(always)]` private constructors are deliberately shaped so identical vtables can be deduplicated, improving `Waker::will_wake` pointer comparisons.

## Risks

- Raw waker vtable functions must perfectly balance `into_raw`, `from_raw`, increment, decrement, and `ManuallyDrop`; any mismatch leaks or double-drops the task object.
- `Wake` conversion requires `Send + Sync + 'static`; dropping those bounds would allow a thread-safe `Waker` to contain non-thread-safe state.
- `LocalWake` intentionally permits non-atomic `Rc`; using the resulting `RawWaker` as a cross-thread `Waker` would violate the intended local-only contract.
- Closure helper functions allocate and require `'static` closures, so they are convenient but not zero-allocation at construction time.

## Test/Build Signals

- The file is heavily documented with executor examples but contains no local test module.
- `Wake` and `waker_fn` compile only on targets with pointer atomics; local waker pieces are not behind that gate.
- Correctness should be validated by exercising clone, `wake`, `wake_by_ref`, and drop paths while checking refcounts and callback invocation counts.
- Miri is useful for validating raw pointer ownership handoff through the vtable functions.
