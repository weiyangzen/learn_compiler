# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlist_item.rs

## Purpose
This snapshot verifies allowlisting of an item set containing a constant, struct, and constructor-like function. It demonstrates that bindgen emits the referenced `Foo` type and related public symbols.

## Important APIs/data structures
The exported constant is `FooDefault: u32 = 0`. `Foo` is a `#[repr(C)]` struct with `field: c_int` and derives `Debug`, `Default`, `Copy`, and `Clone`. The extern function `FooNew(value: c_int) -> Foo` returns the struct by value.

## Control flow
No Rust implementation code runs except compile-time layout checks. Runtime control passes through `FooNew` when called by consumers.

## Dependencies
The binding uses `std::os::raw::c_int`, `std::mem::size_of`, `align_of`, and `offset_of!`.

## Integration points
The file is a golden output for item-level allowlisting and by-value FFI return generation.

## Risks
By-value struct ABI correctness depends on `repr(C)` and exact layout. An incorrect field offset or integer type would break callers at the FFI boundary.

## Test/build signals
Layout assertions enforce `Foo` size 4, alignment 4, and `field` at offset 0. Successful compilation also validates the extern function signature.
