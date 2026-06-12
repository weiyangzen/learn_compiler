# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/field_attr_cli.rs

## Purpose
This Rust expectation validates bindgen output for field naming and visibility. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `field_attr_cli` test case. 

## Important APIs and Data Structures
- Structs: `Point`, `Handle`
- Unions: `Data`
- Impl targets: `Default`
- Public fields: `x`, `y`, `i`, `f`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift.

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 42 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`, `Copy, Clone`.
