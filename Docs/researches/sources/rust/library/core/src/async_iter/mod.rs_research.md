# Research: sources/rust/library/core/src/async_iter/mod.rs

## Purpose

`async_iter/mod.rs` is the public module wrapper and documentation entry point for composable asynchronous iteration in `core`. It explains async iterator concepts, declares the module structure, and re-exports the trait and adapter items implemented in child files.

## Important APIs and Data Structures

- `mod async_iter` contains `AsyncIterator`, `IntoAsyncIterator`, forwarding impls, and compiler lang helpers.
- `mod from_iter` contains `FromIter` and `from_iter`.
- `pub use async_iter::{AsyncIterator, IntoAsyncIterator}` exposes the core async iteration traits.
- `pub use from_iter::{FromIter, from_iter}` exposes the synchronous-iterator adapter.
- The module-level documentation describes the `poll_next` contract and the lazy nature of async iterators.

## Control Flow

This file has no runtime control flow beyond module loading and re-exports. Its documentation describes the expected implementation flow: users define a state-holding type, implement `AsyncIterator::poll_next`, and consumers poll the async iterator to receive `Poll<Option<Item>>`.

## Dependencies

The module depends on its two child files, `async_iter.rs` and `from_iter.rs`. The examples and docs refer to `Pin`, `Context`, `Poll`, and the `async_iterator` feature, but those runtime definitions live in the child modules.

## Integration Points

This is the `core::async_iter` namespace surface. It ties the traits, helper adapter, and documentation together so downstream users can import async iteration APIs from one module. The documentation also anchors links used by `async_iter.rs`.

## Risks

The primary risks are API organization and documentation drift. Re-export changes would alter the public namespace. Documentation that diverges from the actual `poll_next` contract or feature gates could mislead implementers, especially around laziness, terminal `Ready(None)`, and task wakeup expectations.

## Test and Build Signals

Signals include rustdoc generation for module links, compile tests for the documentation examples under the `async_iterator` feature, and public import tests for `core::async_iter::{AsyncIterator, IntoAsyncIterator, FromIter, from_iter}`.
