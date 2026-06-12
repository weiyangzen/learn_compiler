# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1514.rs

## Purpose
This Rust expectation validates bindgen output for regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1514` test case. 

## Important APIs and Data Structures
- Structs: `Thing`, `Thing_Inner`, `Thing_AnotherInner`
- Impl targets: `Default`
- Public fields: `_address`, `_phantom_0`, `ptr`, `_base`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 36 lines of expected output; records derive set `Debug, Default, Copy, Clone`, `Debug, Copy, Clone`.
