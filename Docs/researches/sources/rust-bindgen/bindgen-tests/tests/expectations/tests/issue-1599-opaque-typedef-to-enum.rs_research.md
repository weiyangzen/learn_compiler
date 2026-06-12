# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1599-opaque-typedef-to-enum.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1599-opaque-typedef-to-enum` test case. 

## Important APIs and Data Structures
- Type aliases: `a`, `d`
- Constants: `a_b`, `a_c`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 5 lines of expected output.
