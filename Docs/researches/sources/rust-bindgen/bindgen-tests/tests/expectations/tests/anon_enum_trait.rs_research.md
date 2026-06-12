# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_enum_trait.rs

## Purpose
This snapshot verifies anonymous enum generation for C++ trait-like structs with associated type aliases and constants.

## Important APIs/data structures
`DataType` is an addressable one-byte struct with aliases `DataType_value_type`, `work_type`, `channel_type`, and `vec_type`. Its anonymous enum is `DataType__bindgen_ty_1` with `generic_type = 0`, surfaced through several constants. `Foo` is another addressable struct with anonymous enum `Foo__bindgen_ty_1` and constants `Foo_Bar` and `Foo_Baz`.

## Control flow
There is no runtime flow. The file contains a layout assertion for `Foo`; `DataType` uses the same one-byte addressable pattern.

## Dependencies
The code uses generic Rust type aliases, enum derives, and standard layout assertions.

## Integration points
This is a golden output for C++ trait/static enum patterns mapped into Rust aliases and constants.

## Risks
Alias chains must preserve generic identity. Several constants intentionally map to the same enum variant, so deduplication would lose source names.

## Test/build signals
Compilation validates alias chains and enum constants. Layout checks enforce `Foo` size and alignment of 1.
