# Research: sources/rust/library/core/src/future/poll_fn.rs

## Purpose

`poll_fn.rs` implements `future::poll_fn`, which adapts a closure returning `Poll<T>` into a `Future<Output = T>`.

## Important APIs and Data Structures

- `poll_fn<T, F>(f: F) -> PollFn<F>` requires `F: FnMut(&mut Context<'_>) -> Poll<T>`.
- `PollFn<F>` stores the closure.
- `impl Future for PollFn<F>` invokes the closure on each poll.
- `impl Unpin for PollFn<F>` is provided when `F: Unpin`.
- `Debug` prints an empty `PollFn` struct.

## Control Flow

Calling `poll_fn` captures the closure. Polling the returned future projects to the stored closure and calls it with the current `Context`. The closure fully controls whether the future is ready or pending.

## Dependencies

The file depends on `fmt`, `Future`, `Pin`, and `task::{Context, Poll}`. Its examples also show integration with `pin!` and nested futures.

## Integration Points

`poll_fn` is re-exported from `core::future` and is used by the unstable `join!` implementation. It is a low-level bridge between manual polling code and the `Future` trait.

## Risks

The `Future` impl uses `get_unchecked_mut` to access the closure while pinned. This is sound only because the field is not moved. Closure authors must not move out of pinned captures if they rely on pinning guarantees.

## Test and Build Signals

Signals include doctests for simple polling and pinned-state examples, trait impl tests for `Unpin`, and combinator tests that validate the closure is called with the executor's current context.
