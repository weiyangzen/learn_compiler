# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/array-of-zero-sized-types.rs

## Purpose
This snapshot verifies bindgen's handling of arrays of otherwise empty C++ types. Empty types get an address byte, making arrays addressable and sized.

## Important APIs/data structures
`Empty` is a one-byte `#[repr(C)]` struct with `_address: u8`. `HasArrayOfEmpty` contains `empties: [Empty; 10]` and does not need its own synthetic address byte because the array already gives it size.

## Control flow
There is no runtime code. Compile-time assertions validate the layout.

## Dependencies
The file depends on standard memory layout functions and `offset_of!`.

## Integration points
This is a golden output for zero-sized type prevention in C++ binding generation.

## Risks
If `Empty` were emitted as truly zero-sized, arrays would have incorrect C++ ABI behavior. If `HasArrayOfEmpty` gained an extra address byte, its size would be wrong.

## Test/build signals
Assertions enforce `Empty` size/alignment 1 and `HasArrayOfEmpty` size 10, alignment 1, with the array at offset 0.
