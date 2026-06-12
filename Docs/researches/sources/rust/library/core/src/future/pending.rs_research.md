# Research: sources/rust/library/core/src/future/pending.rs

## Purpose

`pending.rs` implements `future::pending`, a named future that never resolves.

## Important APIs and Data Structures

- `Pending<T>` stores `PhantomData<fn() -> T>` and is `must_use`.
- `pending<T>() -> Pending<T>` constructs the future.
- `impl Future for Pending<T>` always returns `Poll::Pending`.
- `Debug` prints an empty `Pending` struct and `Clone` returns a new pending future.

## Control Flow

Construction only records the output type. Every poll ignores the context and returns `Pending`, so no value is ever produced and no wakeup is registered by this future itself.

## Dependencies

The file depends on `fmt::Debug`, `Future`, `marker::PhantomData`, `Pin`, and `task::{Context, Poll}`.

## Integration Points

`pending` is re-exported from `core::future` and is useful in examples, tests, and combinators that need a future with a known output type that never completes.

## Risks

Because no waker is registered, polling `Pending` alone will not schedule progress. This is correct but important for executor tests. The phantom type should not impose ownership or variance surprises.

## Test and Build Signals

Signals include doctests for `pending().await`, trait impl checks for `Debug` and `Clone`, and future combinator tests where pending branches should never complete.
