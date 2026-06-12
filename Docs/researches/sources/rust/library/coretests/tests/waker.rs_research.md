# Research: sources/rust/library/coretests/tests/waker.rs

## Purpose

`waker.rs` verifies low-level `std::task::Waker` behavior in `coretests`, especially raw waker getter exposure and const construction of no-op wakers/contexts.

## Important APIs and Data Structures

- `RawWaker::new` constructs raw waker handles from a data pointer and `RawWakerVTable`.
- `Waker::from_raw` converts raw handles into safe `Waker` values under an unsafe contract.
- `Waker::data()` and `Waker::vtable()` expose the stored raw pointer and vtable.
- `WAKER_VTABLE` is a static `RawWakerVTable` whose clone function increments the encoded pointer value.
- The nested `nop_waker` module defines `NOP_RAWWAKER`, `NOP_WAKER`, and `NOP_CONTEXT` as const task primitives.

## Control Flow

`test_waker_getters` builds a raw waker with an address-like pointer value of `42`, converts it to `Waker`, and checks that the exposed data and vtable match. It then clones the waker and verifies that the clone vtable path produced a data value of `43`.

The `nop_waker::test_const_waker` path creates a const `Context` from a const `Waker`, polls `future::ready(1)` once through `Pin`, and expects `Poll::Ready(1)`.

## Dependencies

The file depends on `std::ptr`, `std::task::{RawWaker, RawWakerVTable, Waker}`, and in the nested module on `core::future`, `core::pin::Pin`, and `core::task::{Context, Poll}`.

## Integration Points

These tests exercise the public task API surface exposed by `std`/`core` and protect raw waker ABI behavior used by executors. The const no-op waker regression references a Rust issue and validates that const task contexts can support simple future polling.

## Risks

Raw wakers rely on unsafe vtable contracts; an incorrect clone/drop/wake implementation can leak, double-drop, or produce invalid pointers. The test intentionally uses provenance-free pointer construction and only inspects the value; extending it to dereference the pointer would be unsound.

## Test and Build Signals

Passing `coretests` should run both `#[test]` functions. Compile success also signals that const `RawWaker`, `Waker::from_raw`, and `Context::from_waker` construction remain accepted by the compiler.
