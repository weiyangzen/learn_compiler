# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/explicit-padding.rs

## Purpose
This Rust expectation validates bindgen output for layout padding. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `explicit-padding` test case. 

## Important APIs and Data Structures
- Structs: `pad_me`
- Unions: `dont_pad_me`
- Impl targets: `Default`
- Public fields: `first`, `__bindgen_padding_0`, `second`, `third`, `__bindgen_padding_1`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
explicit padding fields can become stale if clang layout computation changes.

## Test and Build Signals
Contains 48 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`, `Copy, Clone`.
