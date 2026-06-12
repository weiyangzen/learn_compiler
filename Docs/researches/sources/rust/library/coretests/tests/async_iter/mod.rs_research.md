# Research: sources/rust/library/coretests/tests/async_iter/mod.rs

## Purpose

Tests basic `AsyncIterator` to `IntoAsyncIterator` conversion behavior.

## Important APIs and Data Structures

Important APIs are `core::async_iter::{self, AsyncIterator, IntoAsyncIterator}`, `pin!`, and `Poll`.

## Control Flow

The test creates an empty async iterator, converts it with `into_async_iter`, pins it, and verifies polling the next item returns `Poll::Ready(None)`.

## Dependencies

Depends on core async iterator traits, pinning support, and task polling types.

## Integration Points

Included as the async iterator test module in coretests.

## Risks

Coverage is intentionally minimal and only validates the empty iterator path, not custom async iterator state machines.

## Test and Build Signals

Test signal is passing `into_async_iter` with ready-empty polling.
