# Research: sources/rust/library/std/src/thread/functions.rs

## Purpose
This file implements public free functions in `std::thread`: spawning, yielding, panic-state query, sleeping, parking, timed parking, sleep-until, and available parallelism.

## Important APIs/Data Structures
Key APIs are `spawn`, `yield_now`, `panicking`, deprecated `sleep_ms`, `sleep`, unstable `sleep_until`, `park`, deprecated `park_timeout_ms`, `park_timeout`, and `available_parallelism`. `PanicGuard` aborts if park operations unwind.

## Control Flow
`spawn()` delegates to `Builder::new().spawn()` and panics on OS thread creation failure. Sleep and yield delegate to platform thread functions. `park()` and `park_timeout()` create `PanicGuard`, call the current thread's parker through `current()`, and `forget` the guard on success. `available_parallelism()` delegates to the platform implementation each call.

## Dependencies
It depends on `Builder`, `current`, `JoinHandle`, `forget`, `NonZero`, platform thread backend `imp`, `Duration`, `Instant`, `io`, and panic-state support.

## Integration Points
`thread/mod.rs` re-exports these functions. `id.rs` uses `yield_now` in its spinlock fallback. `scoped.rs` and tests use `park`/`unpark` coordination through `Thread`.

## Risks
Parking APIs have strong memory-ordering expectations and must not unwind because synchronization internals may be left inconsistent. `sleep_until` is unstable and platform-specific. `available_parallelism()` is intentionally approximate and may overcount or undercount under cgroups, affinity masks, VMs, or job limits.

## Test/Build Signals
`thread/tests.rs` covers spawn, scheduling, panic join results, park/unpark, timed park, and `sleep_ms` smoke. Platform-specific tests cover sleep and available parallelism elsewhere in std.
