# Research: sources/rust/library/std/src/sync/mpmc/utils.rs

## Purpose

`utils.rs` provides small performance primitives used by the internal MPMC channel implementation: cache-line padding to reduce false sharing and adaptive spin/yield backoff for retry loops.

## Important APIs and Data Structures

- `CachePadded<T>` wraps a value and applies target-specific `repr(align(...))` attributes.
- `CachePadded::new(value)` constructs the padded wrapper.
- `Deref` and `DerefMut` expose the wrapped value transparently.
- `Backoff` stores a `Cell<u32>` step counter.
- `Backoff::spin_light()` performs quadratic `spin_loop()` iterations capped by `SPIN_LIMIT`.
- `Backoff::spin_heavy()` spins at first, then calls `thread::yield_now()` after the spin limit.
- `SPIN_LIMIT` is `6`.

## Control Flow

Cache padding is compile-time controlled through `cfg_attr` per target architecture. Known larger cache-line targets get 128 or 256 byte alignment, smaller targets get 32 byte alignment, and the default path uses 64 byte alignment.

Backoff starts at step zero. Each call computes a quadratic spin count from the current step, performs lightweight CPU pause instructions, and increments the step. Heavy backoff changes behavior after `SPIN_LIMIT` by yielding the current thread instead of continuing to busy-spin.

## Dependencies

This file depends on `crate::cell::Cell`, `crate::hint::spin_loop`, `crate::thread::yield_now`, and `crate::ops::{Deref, DerefMut}`. Its architecture assumptions are documented inline with references to CPU/cache-line sources but are implemented only through Rust target `cfg` checks.

## Integration Points

`Backoff` is used by channel loops that need to retry after races or wait for rendezvous packets without immediately parking. `CachePadded` is a general internal utility for channel state that should not share cache lines with unrelated atomics.

## Risks

Alignment choices affect memory footprint and contention behavior across architectures. Too little alignment risks false sharing; too much wastes memory. Backoff changes can affect latency, CPU burn, and fairness under contention. Because `Backoff` uses `Cell`, it is intended as a local, single-thread state object rather than shared synchronization state.

## Test and Build Signals

Build signals include successful compilation for all target-specific alignment configurations. Behavioral signals are indirect: MPMC channel stress tests should avoid excessive contention regressions, and rendezvous/blocking paths should not spin forever when progress depends on another thread.
