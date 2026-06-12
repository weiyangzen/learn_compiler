# Research: sources/rust/library/core/src/future/join.rs

## Purpose

`join.rs` implements the unstable variadic `future::join!` macro. It produces a future that polls multiple futures concurrently and resolves to a tuple of all outputs once every input is ready.

## Important APIs and Data Structures

- `join!` is the public unstable macro.
- `join_internal!` recursively records each future's tuple position and emits the async polling body.
- `MaybeDone<F>` stores `Future(F)`, `Done(F::Output)`, or `Taken`.
- `MaybeDone::take_output` extracts completed output.
- `impl Future for MaybeDone<F>` polls the wrapped future and stores its output without panicking when polled again after completion.

## Control Flow

The macro wraps each input in `MaybeDone::Future`, pins the tuple, and uses `poll_fn` to poll every element on each wake. It does not stop at the first ready future; it records all ready outputs and returns `Pending` until all entries report ready. Once complete, it mutably accesses the tuple and takes each stored output to form the result tuple.

## Dependencies

The file depends on `UnsafeCell` imports for macro context, `Future`, `poll_fn`, `mem::replace`, `Pin`, `Context`, `Poll`, and the `ready!` macro. It is gated by `future_join`.

## Integration Points

The macro is re-exported from `future::mod`. It integrates with the core `Future` trait, pin projection, `poll_fn`, and async blocks generated inside the macro expansion.

## Risks

The macro uses unsafe pin projection into tuple fields. Its tuple-position muncher must preserve field order and avoid leaking implementation details. `MaybeDone::Taken` is unreachable in normal flow, so double extraction or malformed macro expansion would be a logic bug. Polling all futures each time is intentional and must be preserved for eager concurrency.

## Test and Build Signals

Signals include feature-gated macro compiletests, polling-order tests showing concurrent progress, tuple arity tests, pin-safety checks, and doctests for two and three future joins.
