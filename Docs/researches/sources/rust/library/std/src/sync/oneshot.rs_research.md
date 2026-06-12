# Research: sources/rust/library/std/src/sync/oneshot.rs

## Purpose

`oneshot.rs` implements an experimental single-producer single-consumer channel API. It wraps an internal capacity-one MPMC synchronous channel but consumes sender and receiver handles in operations to enforce one-use semantics at the API level.

## Important APIs and Data Structures

- `channel<T>()` returns `(Sender<T>, Receiver<T>)` by calling `mpmc::sync_channel(1)`.
- `Sender<T>` wraps `mpmc::Sender<T>`.
- `Receiver<T>` wraps `mpmc::Receiver<T>`.
- `Sender::send(self, T)` consumes the sender and returns `Result<(), SendError<T>>`.
- `Receiver::recv(self)` consumes the receiver and blocks for a value.
- `Receiver::try_recv(self)` returns either a value, `Empty(Receiver<T>)`, or `Disconnected`.
- `Receiver::recv_timeout(self, Duration)` and `recv_deadline(self, Instant)` return `Timeout(Receiver<T>)` on retryable timeout.
- Errors: `TryRecvError<T>` and `RecvTimeoutError<T>`.

## Control Flow

Channel construction creates a bounded internal channel of capacity one. Sending consumes `Sender`, delegates to `mpmc::Sender::send`, and therefore cannot be repeated through the same handle. Receiving consumes `Receiver`; retryable failure variants carry the receiver back so the caller can try again.

Timeout/deadline and nonblocking receive map MPMC empty/timeout/disconnected errors into oneshot-specific errors. `Disconnected` drops the receiver because no future value can arrive, while `Empty` and `Timeout` preserve the receiver for later use.

## Dependencies

This file depends on internal `mpmc`, MPSC `SendError` and `RecvError`, `Duration`, `Instant`, formatting, and `error::Error`.

## Integration Points

The module exposes `std::sync::oneshot` behind the `oneshot_channel` feature. It reuses MPMC channel mechanics and MPSC error types for send/recv compatibility while adding ownership-preserving retry errors for receiver operations.

## Risks

The single-use API relies on consuming methods, not a distinct low-level channel flavor. `unsafe impl Sync for Sender<T>` and `Receiver<T>` is justified because shared references cannot send or receive without ownership; adding by-reference operations would invalidate that reasoning. Retryable error variants must return the receiver or users would lose the channel on empty/timeout.

## Test and Build Signals

Signals include feature-gated docs, send/recv success, send failure after receiver drop, receive failure after sender drop, `try_recv` and timeout returning receiver for retry, deadline behavior, and compile-fail tests for non-`Send` payloads crossing threads.
