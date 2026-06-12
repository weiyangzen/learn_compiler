# Research: sources/rust/library/core/src/future/into_future.rs

## Purpose

`into_future.rs` defines `IntoFuture`, the conversion trait used by `.await` before polling. It lets non-`Future` builder types opt into await syntax by producing a real future.

## Important APIs and Data Structures

- `IntoFuture` has associated `Output` and `IntoFuture: Future<Output = Self::Output>`.
- `into_future(self)` is the `#[lang = "into_future"]` method.
- Blanket `impl<F: Future> IntoFuture for F` returns the future unchanged.

## Control Flow

When `.await` is applied, lowering first calls `IntoFuture::into_future`. Existing futures pass through the blanket impl. Builder-style types can consume themselves and return a separate future such as `Ready<T>`.

## Dependencies

The file depends on `crate::future::Future` and compiler diagnostics for awaited non-futures. It is stable under the `into_future` feature.

## Integration Points

This trait is part of `.await` desugaring, generic async API bounds, and async builder patterns. It also connects with the readiness helpers in this module via examples and common implementations.

## Risks

Incorrect trait bounds can make `.await` diagnostics worse or accept types that cannot actually be polled. Builder implementations must ensure `IntoFuture::Output` matches the produced future's `Output`.

## Test and Build Signals

Signals include compiletests for `.await` desugaring, diagnostics for non-awaitable types, generic `IntoFuture` bounds, and rustdoc examples showing pass-through futures and builder conversion.
