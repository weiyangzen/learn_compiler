# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/forward_declared_struct.rs

## Purpose
This Rust expectation validates bindgen output for forward declarations. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `forward_declared_struct` test case. 

## Important APIs and Data Structures
- Structs: `a`, `c`
- Public fields: `b`, `d`

## Control Flow
compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift.

## Risks
forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 23 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`.
