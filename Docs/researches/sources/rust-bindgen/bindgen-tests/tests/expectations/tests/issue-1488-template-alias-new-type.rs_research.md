# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1488-template-alias-new-type.rs

## Purpose
This Rust expectation validates bindgen output for template handling, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1488-template-alias-new-type` test case. 

## Important APIs and Data Structures
- Structs: `Wrapped`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
template instantiation names and typedef aliases can collide or be emitted in the wrong namespace.

## Test and Build Signals
Contains 4 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
