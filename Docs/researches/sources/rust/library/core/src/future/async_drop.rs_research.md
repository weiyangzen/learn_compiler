# Research: sources/rust/library/core/src/future/async_drop.rs

## Purpose

`async_drop.rs` defines the unstable language surface for asynchronous destruction. It provides the `AsyncDrop` lang trait and the compiler-replaced `async_drop_in_place` lang function.

## Important APIs and Data Structures

- `AsyncDrop` is `#[lang = "async_drop"]` and contains `async fn drop(self: Pin<&mut Self>)`.
- `async_drop_in_place<T: ?Sized>` is `#[lang = "async_drop_in_place"]` and returns a future that performs async drop glue.

## Control Flow

The trait method is not meant for explicit user calls; the compiler calls it when values with async destructors leave scope. `async_drop_in_place` has a placeholder body because rustc replaces it with real drop glue during lowering/codegen.

## Dependencies

The file imports `Future`, `Pin`, `Context`, and `Poll` for language item signatures and documentation. It is gated by the unstable `async_drop` feature.

## Integration Points

This file integrates directly with compiler lang-item lookup, destructor lowering, pinning rules, and future generation. It also interacts with the normal `Drop`/`Copy` exclusivity model documented in the file.

## Risks

Async destructor semantics are unstable and compiler-owned. The safety contract for `async_drop_in_place` requires the pointer to remain valid until the returned future completes, not merely for the call. Any mismatch between the trait signature and compiler lowering can cause unsound drop behavior.

## Test and Build Signals

Signals include feature-gated compiletests for `async_drop`, lang item resolution, pinning/drop order tests, and compiler tests proving `async_drop_in_place` is replaced rather than executing its placeholder body.
