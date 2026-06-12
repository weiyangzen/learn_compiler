# Research: sources/rust/library/core/src/task/poll.rs

## Purpose

`poll.rs` defines `Poll<T>`, the enum that represents whether asynchronous computation has produced a value or must be polled again after wakeup. It also provides convenience mapping methods and unstable `Try` trait integrations for propagating errors inside poll-returning code.

This file is central to the `Future::poll` contract: `Ready(T)` carries a completed value, while `Pending` requires the callee to arrange wakeup before progress can resume.

## Important APIs/Data Structures

- `Poll<T>` is a lang item with two variants:
  - `Poll::Ready(T)` means a value is available now.
  - `Poll::Pending` means progress cannot continue yet and wakeup has been scheduled.
- Derived traits include `Copy`, `Clone`, `Debug`, `Eq`, `PartialEq`, `Ord`, `PartialOrd`, and `Hash`.
- Core methods on `Poll<T>`:
  - `map` transforms a ready value and preserves `Pending`.
  - `is_ready` and `is_pending` are const status checks.
- Specialized methods:
  - `Poll<Result<T, E>>::map_ok` and `map_err`.
  - `Poll<Option<Result<T, E>>>::map_ok` and `map_err`.
- `From<T> for Poll<T>` wraps a value in `Poll::Ready`.
- Unstable `Try` and `FromResidual` impls support `?` for `Poll<Result<T, E>>` and `Poll<Option<Result<T, E>>>`.

## Control Flow

All public transformations are simple matches over the enum. `map` applies its closure only to `Ready(t)`. For `Poll<Result<T, E>>`, `map_ok` applies its closure only to `Ready(Ok(t))`, while `map_err` applies only to `Ready(Err(e))`; `Pending` is propagated unchanged. The `Option<Result<...>>` variants add pass-through handling for `Ready(None)`.

The `Try` implementation for `Poll<Result<T, E>>` branches as follows: `Ready(Ok(x))` continues with `Poll::Ready(x)`, `Ready(Err(e))` breaks with `Err(e)`, and `Pending` continues with `Poll::Pending`. The `Poll<Option<Result<T, E>>>` implementation mirrors this while preserving `Ready(None)` as a continuing output. `FromResidual` converts error residuals back into ready error polls.

## Dependencies

- `crate::ops::{Try, FromResidual, ControlFlow}` supplies unstable try-trait v2 integration.
- `crate::convert::Infallible` is used in residual types.
- `core::future::Future::poll` returns this type through the public async contract.
- Lang attributes `#[lang = "Poll"]`, `#[lang = "Ready"]`, and `#[lang = "Pending"]` connect the enum and variants to compiler lowering.

## Integration Points

- `task/mod.rs` reexports `Poll` as `core::task::Poll`.
- `ready.rs` pattern-matches on `Poll::Ready` and `Poll::Pending`.
- `Future::poll`, executor code, stream-like APIs, and manual async state machines all use this enum.
- The unstable `Try` impls allow `?` to compose fallible poll-returning operations once the corresponding feature is enabled.

## Risks

- The `Pending` contract is semantic, not enforced by the type. Returning `Pending` without arranging wakeup can deadlock an async task.
- `Try` impl behavior must preserve `Pending`; treating it as an error or completion would break async composition.
- `map_ok`/`map_err` for nested `Option<Result<...>>` have multiple pass-through states, so accidental variant reshuffling would be a behavioral regression.
- Lang item names and variants are compiler-facing and must remain stable for async lowering.

## Test/Build Signals

- Unit or doctest examples cover `map`, `map_ok`, `map_err`, `is_ready`, `is_pending`, and `From<T>`.
- Feature-gated compile tests should exercise `?` over `Poll<Result<...>>` and `Poll<Option<Result<...>>>`.
- Compiler tests should verify the lang item remains usable by future lowering and task APIs.
- Const-eval tests should cover `is_ready` and `is_pending` as const functions.
