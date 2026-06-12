# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1281.rs

## Purpose
This Rust expectation validates bindgen output for regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1281` test case. 

## Important APIs and Data Structures
- Structs: `bar`, `foo`, `baz`
- Type aliases: `bar_t`
- Public fields: `u`, `foo`, `f`

## Control Flow
compile-time `const` blocks assert sizes, alignments, and field offsets; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift.

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 35 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`.
