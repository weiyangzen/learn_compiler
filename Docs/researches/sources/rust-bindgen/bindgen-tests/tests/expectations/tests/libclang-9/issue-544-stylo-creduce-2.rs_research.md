# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/libclang-9/issue-544-stylo-creduce-2.rs

## Purpose

This libclang 9 issue regression validates alias generation for a reduced Stylo C++ case. It ensures an empty opaque array helper, a zero-sized `Foo`, and nested aliases are emitted without recursion or naming failures.

## Important APIs and Data Structures

Structs include `__BindgenOpaqueArray`, `Foo`. Type aliases include `Foo_FirstAlias`, `Foo_SecondAlias`. Representation attributes observed: `C`. Derive sets include `PartialEq, Eq, Copy, Clone, Debug, Hash`, `Debug, Copy, Clone`.  There are 1 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Control flow is limited to generated constructors and default implementations. These zero-initialize C-compatible records and otherwise leave behavior to consumers that fill fields before FFI use.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Because this is version-specific output, libclang version selection is part of the expected build signal.
