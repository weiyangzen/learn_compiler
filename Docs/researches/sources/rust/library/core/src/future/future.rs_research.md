# Research: sources/rust/library/core/src/future/future.rs

## Purpose

`future.rs` defines the stable `Future` trait, the core abstraction for asynchronous computations in Rust.

## Important APIs and Data Structures

- `Future` is `#[lang = "future_trait"]` with associated `type Output`.
- `Future::poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>` is `#[lang = "poll"]`.
- Blanket impl for `&mut F` delegates to `F` when `F: Future + Unpin`.
- Blanket impl for `Pin<P>` delegates through `Pin::as_deref_mut` when `P: DerefMut<Target: Future>`.

## Control Flow

Executors drive futures by repeatedly calling `poll`. A future returns `Pending` after registering the current task's waker, then later returns `Ready(output)`. The reference and pin wrapper impls forward polling to the underlying future without changing its output type.

## Dependencies

The file depends on `crate::pin::Pin`, `crate::task::{Context, Poll}`, and `crate::ops::DerefMut`. It is tied to compiler support for `async`/`.await` through lang items.

## Integration Points

Every async block and async function lowers to a type implementing this trait. The trait integrates with `IntoFuture`, task wakeups, `Pin`, and all executor/runtime code in `std` and the ecosystem.

## Risks

The contract after `Ready` is intentionally loose but must never permit undefined behavior from safe repeated polling. Implementors must not block and must update stored wakers correctly. The forwarding impls must preserve pinning invariants.

## Test and Build Signals

Signals include language tests for async/await lowering, trait object and blanket impl behavior, rustdoc examples, and executor tests that validate `Pending`/waker/`Ready` semantics.
