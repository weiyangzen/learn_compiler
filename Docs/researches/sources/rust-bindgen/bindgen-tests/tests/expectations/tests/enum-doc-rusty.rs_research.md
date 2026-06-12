# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-doc-rusty.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-doc-rusty` test case. 

## Important APIs and Data Structures
- Enums: `B`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; documentation comments and rustbindgen doc directives must remain attached to the intended items.

## Test and Build Signals
Contains 21 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
