# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1198-alias-rust-enum.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1198-alias-rust-enum` test case. 

## Important APIs and Data Structures
- Enums: `MyDupeEnum`, `MyOtherDupeEnum`
- Constants: `A_alias`, `C_alias`
- Impl targets: `MyDupeEnum`, `MyOtherDupeEnum`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations.

## Test and Build Signals
Contains 19 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
