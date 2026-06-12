# Research: sources/rust/library/core/src/future/ready.rs

## Purpose

`ready.rs` implements `future::ready`, a named future that immediately resolves with a stored value.

## Important APIs and Data Structures

- `Ready<T>(Option<T>)` stores the value until first poll or `into_inner`.
- `ready<T>(t: T) -> Ready<T>` constructs the future.
- `impl Future for Ready<T>` returns `Poll::Ready` and takes the value.
- `Ready::into_inner` consumes the wrapper and returns the value.
- `Ready<T>` derives `Debug` and `Clone` and implements `Unpin`.

## Control Flow

Construction wraps the value in `Some`. Polling takes the option and returns `Ready(value)`. Polling again panics because the option is empty. `into_inner` follows the same one-shot ownership model without polling.

## Dependencies

The file depends on `Future`, `Pin`, and `task::{Context, Poll}`.

## Integration Points

`ready` and `Ready` are re-exported from `core::future`, used by `IntoFuture` examples, and commonly used to produce immediately available futures without anonymous async blocks.

## Risks

The panic-on-repoll behavior is acceptable under the `Future` contract but must stay clear in diagnostics. `Clone` clones the internal `Option<T>`, so cloned ready futures each hold their own cloned value when `T: Clone`.

## Test and Build Signals

Signals include doctests for `.await` and `into_inner`, tests for panic after completion, and API stability checks for the named `Unpin` future.
