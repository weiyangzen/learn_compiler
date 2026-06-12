# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1285.rs

## Purpose
This Rust expectation validates bindgen output for regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1285` test case. 

## Important APIs and Data Structures
- Structs: `foo`
- Unions: `foo__bindgen_ty_1`
- Impl targets: `Default`
- Public fields: `bar`, `a`, `b`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 49 lines of expected output; has compile-time layout assertions; records derive set `Copy, Clone`.
