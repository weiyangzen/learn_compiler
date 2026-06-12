# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-doc.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-doc` test case. 

## Important APIs and Data Structures
- Type aliases: `B`
- Constants: `B_VAR_A`, `B_VAR_B`, `B_VAR_C`, `B_VAR_D`, `B_VAR_E`, `B_VAR_F`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; documentation comments and rustbindgen doc directives must remain attached to the intended items.

## Test and Build Signals
Contains 18 lines of expected output.
