# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlisted-item-references-no-partialeq.rs

## Purpose
This snapshot verifies that allowlisted dependency traversal does not force `PartialEq` onto referenced types when the source configuration excludes it.

## Important APIs/data structures
`NoPartialEq` is an addressable one-byte `#[repr(C)]` struct deriving `Debug`, `Default`, `Copy`, and `Clone`. `AllowlistMe` wraps it in field `a: NoPartialEq` and has the same derives.

## Control flow
There is no runtime behavior. Layout assertion blocks are the only generated checks.

## Dependencies
The file uses `std::mem::{size_of, align_of, offset_of}` through fully qualified paths.

## Integration points
This is a golden output for allowlist reference retention and trait derive selection.

## Risks
Adding `PartialEq` would change the expected trait surface. Removing the referenced type would make `AllowlistMe` invalid. The address-byte representation must remain stable for empty C++ class layout.

## Test/build signals
Compile-time checks enforce one-byte size/alignment for both structs and offset 0 for `AllowlistMe::a`.
