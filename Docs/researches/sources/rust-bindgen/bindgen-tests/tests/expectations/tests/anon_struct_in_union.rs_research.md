# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_struct_in_union.rs

## Purpose
This snapshot verifies representation of an anonymous struct nested inside a union field.

## Important APIs/data structures
The top-level `s` struct contains `u: s__bindgen_ty_1`. The generated union `s__bindgen_ty_1` contains `field: s__bindgen_ty_1_inner`, and the inner struct has `b: c_int`.

## Control flow
No ordinary runtime logic exists. `Default` implementations for the union and outer struct zero-initialize through `MaybeUninit`, `write_bytes`, and `assume_init`.

## Dependencies
The file depends on `std::os::raw::c_int`, standard memory APIs, and layout introspection.

## Integration points
It is a golden output for anonymous record naming inside unions and for safe-enough generated layout wrappers around C unions.

## Risks
Union field access remains unsafe for consumers. The generated anonymous type names must remain stable enough for snapshot compatibility, and all offsets must remain zero for ABI correctness.

## Test/build signals
Assertions enforce size/alignment 4 for the inner struct, union, and outer struct, with all relevant fields at offset 0.
