# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/no_default.rs

## Purpose

This expectation validates a source annotation that suppresses generated `Default` for otherwise defaultable structs. It keeps debug and copy derives where allowed.

## Important APIs and Data Structures

Structs include `DefaultButWait`, `DefaultButWaitDerived`. Representation attributes observed: `C`. Derive sets include `Debug, Copy, Clone`.  There are 1 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Control flow is limited to generated constructors and default implementations. These zero-initialize C-compatible records and otherwise leave behavior to consumers that fill fields before FFI use.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Trait-derive presence or absence is itself a test signal for bindgen option handling.
