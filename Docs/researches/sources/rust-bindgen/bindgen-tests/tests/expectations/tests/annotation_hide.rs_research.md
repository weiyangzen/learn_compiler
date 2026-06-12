# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/annotation_hide.rs

## Purpose
This snapshot verifies handling of source annotations that hide selected fields or declarations from generated Rust while preserving visible records.

## Important APIs/data structures
`D` is a `#[repr(C)]`, `#[repr(align(4))]` one-byte addressable struct, indicating hidden content still affects alignment. `NotAnnotated` is a normal `#[repr(C)]` struct with `foo: c_int`.

## Control flow
There is no runtime code. Compile-time assertion blocks validate the generated layout.

## Dependencies
The file depends on `std::os::raw::c_int` and standard memory layout APIs.

## Integration points
It is a golden output for bindgen annotation handling, especially the interaction between hidden members and preserved ABI layout.

## Risks
Hiding a field while losing its alignment impact would make `D` ABI-incompatible. Conversely, exposing hidden declarations would violate the annotation contract.

## Test/build signals
Assertions require `D` size 4 and alignment 4, despite only containing `_address: u8`; `NotAnnotated` must be size 4, alignment 4, with `foo` at offset 0.
