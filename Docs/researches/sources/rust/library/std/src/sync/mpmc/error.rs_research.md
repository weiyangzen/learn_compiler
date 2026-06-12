# Research: sources/rust/library/std/src/sync/mpmc/error.rs

## Purpose

`error.rs` defines and re-exports error types for the unstable MPMC channel API, keeping it aligned with existing `std::sync::mpsc` error shapes where possible.

## Important APIs and Data Structures

- Re-exports: `RecvError`, `RecvTimeoutError`, `SendError`, `TryRecvError`, and `TrySendError` from `crate::sync::mpsc`.
- `SendTimeoutError<T>` adds MPMC timed-send failure modes: `Timeout(T)` and `Disconnected(T)`.
- Implementations provide `Debug`, `Display`, `Error`, and conversion from `SendError<T>`.

## Control Flow

Timed send operations construct `SendTimeoutError::Timeout` when a deadline expires and `Disconnected` when the receiving side is gone. Conversion from `SendError<T>` preserves the unsent message as a disconnected error.

## Dependencies

The file depends on `sync::mpsc` error types and standard `fmt`/`error` traits.

## Integration Points

All MPMC channel flavors return these errors through `try_send`, `send_timeout`, `send_deadline`, `try_recv`, `recv_timeout`, and related public methods in `mpmc/mod.rs`.

## Risks

Because most errors are re-exported from `mpsc`, public compatibility is tied to the legacy mpsc error contracts. `SendTimeoutError<T>` formatting must not require `T: Debug` for display, and every error path must return ownership of unsent messages.

## Test and Build Signals

Signals include compile tests for trait implementations, formatting assertions if present, send timeout/disconnection tests that verify message recovery, and API compatibility with mpsc-style error matching.
