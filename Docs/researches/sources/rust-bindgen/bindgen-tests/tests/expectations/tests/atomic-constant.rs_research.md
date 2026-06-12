# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/atomic-constant.rs

## Purpose
This snapshot verifies generation of extern static bindings for C atomic-like constants or globals that cannot be represented as plain Rust `const` values.

## Important APIs/data structures
The public API exposes two mutable extern statics, `a` and `b`, both typed as `std::os::raw::c_int`.

## Control flow
There is no control flow. Accessing either symbol is unsafe and goes through global FFI storage.

## Dependencies
The file depends on `std::os::raw::c_int` and Rust's unsafe extern static support.

## Integration points
It is a golden output for bindgen's choice to emit extern statics for globals with atomic or addressable storage semantics.

## Risks
`static mut` is inherently unsafe: reads and writes may race unless callers add synchronization matching the C side. Treating these symbols as constants would lose storage identity.

## Test/build signals
Compilation validates the extern static declarations. Snapshot comparison catches changes between `static mut` and value constants.
