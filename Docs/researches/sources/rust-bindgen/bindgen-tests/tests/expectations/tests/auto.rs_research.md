# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/auto.rs

## Purpose
This snapshot verifies C++ `auto`-related output, including inferred static constants and generated function bindings.

## Important APIs/data structures
`Foo` is a one-byte addressable struct with constant `Foo_kFoo: bool = true`. `Bar` is another one-byte struct. The file also emits extern functions or methods associated with these types, preserving raw C++ link names where needed.

## Control flow
There is no algorithmic Rust code beyond direct FFI declarations and any generated wrappers.

## Dependencies
The file uses bool constants, raw C types where function parameters require them, and standard layout assertions.

## Integration points
It is a golden output for bindgen's handling of C++ inferred values and small addressable class declarations.

## Risks
The inferred constant type must remain `bool`; changing it to an integer would alter the Rust API. Empty class layout relies on `_address: u8`.

## Test/build signals
Layout assertions validate the addressable class sizes and alignments. Compilation validates inferred constant typing and extern signatures.
