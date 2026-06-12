# Research: sources/rust/library/std/src/sync/mpmc/mod.rs

## Purpose

`mpmc/mod.rs` defines the unstable public multi-producer, multi-consumer channel API and dispatches to concrete channel flavors: unbounded list, bounded array, and zero-capacity rendezvous.

## Important APIs and Data Structures

- Constructors: `channel<T>()` for unbounded channels and `sync_channel<T>(cap)` for bounded or zero-capacity channels.
- Public handles: `Sender<T>` and `Receiver<T>` with flavor enums wrapping reference-counted flavor channels.
- Iterators: `Iter`, `TryIter`, and `IntoIter`.
- Public operations include send/try-send/timed-send, recv/try-recv/timed-recv, iterators, `is_empty`, `is_full`, `len`, `capacity`, `same_channel`, `is_disconnected`, `Clone`, `Drop`, and `Debug`.

## Control Flow

Constructors create a flavor channel, wrap it in `counter::new`, and store matching sender/receiver flavor variants. Each public method matches on the flavor and delegates to the concrete channel implementation. Drops call counter release with flavor-specific disconnection callbacks; clones acquire another counted reference. Iterators repeatedly call `recv` or `try_recv` and map errors to `None`.

## Dependencies

The module depends on private submodules `array`, `context`, `counter`, `error`, `list`, `select`, `utils`, `waker`, and `zero`; public error re-exports; `fmt`; unwind-safety traits; and `Duration`/`Instant`.

## Integration Points

`std::sync::mod.rs` exposes this module under the unstable `mpmc_channel` feature. It intentionally mirrors much of `mpsc` channel ergonomics while allowing cloned receivers. Concrete flavor modules plug into the same public API through a common method set.

## Risks

Dispatch must preserve consistent semantics across very different implementations, especially around zero-capacity fullness, buffered disconnection behavior, and timed waits. Drop order is critical because the last sender/receiver triggers flavor-specific wakeups and cleanup. The API is unstable, so docs, feature gates, and diagnostic item names may still change.

## Test and Build Signals

Signals include compile and doctest coverage under `#![feature(mpmc_channel)]`, behavior tests across all capacities, iterator termination after disconnection, clone/drop disconnection behavior, `same_channel` identity checks, and timeout/deadline tests.
