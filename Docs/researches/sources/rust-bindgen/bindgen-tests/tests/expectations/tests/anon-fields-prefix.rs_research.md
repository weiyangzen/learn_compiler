# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon-fields-prefix.rs

## Purpose
This snapshot verifies naming and layout for anonymous fields inside a union, using bindgen's generated type-name prefixing.

## Important APIs/data structures
The public union `color` has fields `u1: color__bindgen_ty_1`, `u2: color__bindgen_ty_2`, and `v3: [c_uchar; 3]`. The generated structs model anonymous RGB and YUV layouts: `color__bindgen_ty_1 { r, g, b }` and `color__bindgen_ty_2 { y, u, v }`.

## Control flow
There is no runtime behavior except a `Default` implementation for `color` that zero-initializes the union with `MaybeUninit` and `write_bytes`.

## Dependencies
The code uses `std::os::raw::c_uchar`, `std::mem`, `std::ptr`, and `offset_of!`.

## Integration points
This file is a golden output for anonymous field naming and union layout generation.

## Risks
Name-prefix collisions are the main risk. Union defaults use unsafe zero initialization, so consumers must still respect active-union-field semantics.

## Test/build signals
Assertions enforce all anonymous structs and the union as size 3, alignment 1, with all union fields at offset 0 and struct byte fields at offsets 0, 1, and 2.
