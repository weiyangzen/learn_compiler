# Research: sources/rust/library/std/tests/sync/lazy_lock.rs

## Purpose
This file tests lazy initialization through `LazyLock`, `LazyCell`, and `OnceLock`, including default construction, static initialization, type inference, mutating forced values, trait bounds, and poison messages.

## Important APIs/Data Structures
The tests use `LazyCell`, `LazyLock`, `OnceLock`, `Mutex`, `AtomicUsize`, `SeqCst`, `panic::catch_unwind`, and threads. `spawn_and_wait` runs a closure in another thread and returns its result.

## Control Flow
Default tests track how many times a `Default` implementation runs. Static tests force lazy values from another thread and again in the parent, confirming one initialization. `static_sync_lazy_via_fn` shows a function-local `OnceLock` pattern. Poison tests trigger panics during initialization and then verify subsequent access panics with the expected `LazyLock` poison message, while the original closure panic message is preserved on first failure.

## Dependencies
It depends on thread support for cross-thread forcing, atomics for call counts, and panic unwinding for poison-message tests.

## Integration Points
The file connects lazy initialization APIs with `Once`/`OnceLock` internals, `Mutex`-protected values, static items, const default construction, and panic poisoning.

## Risks
Lazy initialization must run exactly once under concurrency. Poison paths are sensitive to panic strategy and exact panic messages. `force_mut` must avoid double initialization while allowing mutation through exclusive access.

## Test/Build Signals
Atomic call counts, value assertions, trait assertion for `Send + Sync`, and `#[should_panic]` expected messages are the main signals. No-thread and no-unwind targets skip relevant cases.
