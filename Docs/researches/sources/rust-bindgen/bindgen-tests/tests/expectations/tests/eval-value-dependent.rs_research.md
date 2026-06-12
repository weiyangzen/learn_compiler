# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/eval-value-dependent.rs

## Purpose
This Rust expectation validates bindgen output for constant evaluation. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `eval-value-dependent` test case. 

## Important APIs and Data Structures
- Structs: `e`
- Public fields: `_address`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 7 lines of expected output; records derive set `Debug, Default, Copy, Clone`.
