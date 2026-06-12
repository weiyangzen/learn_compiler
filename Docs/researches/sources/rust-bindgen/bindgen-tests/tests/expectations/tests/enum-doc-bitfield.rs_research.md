# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-doc-bitfield.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, field naming and visibility. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-doc-bitfield` test case. 

## Important APIs and Data Structures
- Structs: `B`
- Constants: `VAR_A`, `VAR_B`, `VAR_C`, `VAR_D`, `VAR_E`, `VAR_F`
- Impl targets: `B`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; documentation comments and rustbindgen doc directives must remain attached to the intended items; bitfield storage order and accessor offsets are target-sensitive.

## Test and Build Signals
Contains 48 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
