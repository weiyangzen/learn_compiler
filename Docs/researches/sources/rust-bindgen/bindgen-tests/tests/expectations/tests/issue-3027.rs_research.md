# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-3027.rs

## Purpose
validates opaque array emission inside a nested namespace.

## Important APIs/Data Structures
module `root::regression`, helper `__BindgenOpaqueArray<T>`, and struct `C { a: __BindgenOpaqueArray<[u8; 3]> }`.

## Control Flow
`Default` for opaque arrays creates a default-filled fixed array; otherwise only layout constants execute at compile time.

## Dependencies
depends on Rust const generics and standard derives; no external symbols.

## Integration Points
integrates bindgen opaque-array helpers with namespaced structs.

## Risks
risk is const-generic default compatibility and incorrect opaque array size/alignment.

## Test/Build Signals
layout assertions check `C` size 3, alignment 1, and field offset 0.
