# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/forward-enum-decl.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, forward declarations. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `forward-enum-decl` test case. 

## Important APIs and Data Structures
- Enums: `CSSPseudoClassType`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 7 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
