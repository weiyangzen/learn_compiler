# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_enum.rs

## Purpose
This snapshot verifies emission of anonymous enum constants associated with a struct, plus a separate named enum.

## Important APIs/data structures
`Test` is a `#[repr(C)]` struct with `foo: c_int` and `bar: f32`, deriving `PartialEq`. The anonymous enum is emitted as `Test__bindgen_ty_1` with variant `T_NONE = 0`, and the compatibility constant `Test_T_NONE`. `Baz` is a named `#[repr(u32)]` enum with `Foo = 0` and `Bar = 1`.

## Control flow
The file has no runtime control flow. It contains layout checks for `Test`.

## Dependencies
It depends on `std::os::raw::c_int` and standard memory layout macros/functions.

## Integration points
This is a golden output for anonymous enum naming and constant alias generation.

## Risks
Anonymous enum name stability matters for downstream code and snapshot tests. Incorrect enum repr or value mapping would break ABI assumptions.

## Test/build signals
Assertions enforce `Test` size 8, alignment 4, `foo` at offset 0, and `bar` at offset 4.
