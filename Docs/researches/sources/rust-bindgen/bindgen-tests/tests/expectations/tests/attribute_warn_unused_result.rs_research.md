# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/attribute_warn_unused_result.rs

## Purpose
This snapshot verifies that functions annotated with C/C++ warn-unused-result metadata become Rust functions marked with `#[must_use]`.

## Important APIs/data structures
`Foo` is an addressable one-byte struct. The extern method symbol `Foo_foo(this: *mut Foo, arg1: c_int) -> c_int` has `#[must_use]` and a `#[link_name]`. A safe-shaped inherent wrapper `unsafe fn foo(&mut self, arg1: c_int) -> c_int` forwards to it. A free function `foo(arg1: c_int) -> c_int` is also emitted.

## Control flow
The wrapper method performs a direct call to `Foo_foo`; otherwise there is no Rust logic.

## Dependencies
The file depends on raw C integer types, FFI link names, and layout assertions.

## Integration points
It is a golden output for attribute detection on extern functions and C++ method wrappers.

## Risks
Dropping `#[must_use]` weakens diagnostics. Incorrect `link_name` values break linking while still type-checking.

## Test/build signals
Layout assertions validate `Foo` size/alignment 1. Compilation validates wrapper-to-extern call shape and `must_use` placement.
