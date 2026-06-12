# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-typedef.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-typedef` test case. 

## Important APIs and Data Structures
- Type aliases: `Enum`, `TypedefFirst`
- Constants: `Enum_Variant`, `TypedefFirst_Variant2`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations.

## Test and Build Signals
Contains 5 lines of expected output.
