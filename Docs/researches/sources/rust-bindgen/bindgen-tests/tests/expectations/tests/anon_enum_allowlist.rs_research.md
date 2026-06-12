# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_enum_allowlist.rs

## Purpose
This snapshot verifies that allowlisting can retain an anonymous enum as a Rust enum when the selected items require enum-style generation.

## Important APIs/data structures
The generated enum `_bindgen_ty_1` is `#[repr(u32)]` and derives `Debug`, `Copy`, `Clone`, `Hash`, `PartialEq`, and `Eq`. Its variants are `NODE_FLAG_FOO = 0` and `NODE_FLAG_BAR = 1`. Public constants alias those variants under the original names.

## Control flow
There is no runtime code.

## Dependencies
The file uses only primitive Rust enum support and standard derives.

## Integration points
It is a golden output for allowlisting anonymous enum constants while preserving strongly typed enum output.

## Risks
If bindgen switches this case to raw integer constants, consumers lose enum typing. If variant values drift, bit-compatible C interop changes.

## Test/build signals
Compilation confirms the constants and enum variants resolve. Snapshot comparison validates the repr, derives, names, and values.
