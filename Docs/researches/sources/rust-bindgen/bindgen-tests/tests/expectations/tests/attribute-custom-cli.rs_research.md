# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/attribute-custom-cli.rs

## Purpose
This snapshot verifies custom attribute injection configured through bindgen's CLI options.

## Important APIs/data structures
`foo_struct` is `#[repr(C)]`, `#[doc(hidden)]`, and derives `Default`. `foo_enum` is `#[repr(u32)]`, has `cfg_attr(test, derive(PartialOrd, Copy))`, and derives `Clone`, `Hash`, `PartialEq`, and `Eq`. `foo_union` is `#[doc(hidden)]` and derives `Clone` and `Copy`. `non_matching` is a plain struct without injected attributes.

## Control flow
There is no runtime logic. Layout assertions validate the records and union.

## Dependencies
The file uses raw C integer types, `ManuallyDrop` for union fields, and standard layout functions.

## Integration points
It is a golden output for regex or item-name based custom attribute injection via CLI.

## Risks
Attribute matching must be precise. Overmatching would decorate `non_matching`; undermatching would miss the intended struct/enum/union. Union trait derives must remain ABI-safe.

## Test/build signals
Assertions validate size, alignment, and offsets for `foo_struct`, `foo_union`, and `non_matching`. Snapshot comparison validates the exact injected attributes.
