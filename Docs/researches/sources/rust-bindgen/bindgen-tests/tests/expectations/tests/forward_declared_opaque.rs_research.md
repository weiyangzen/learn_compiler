# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/forward_declared_opaque.rs

## Purpose
This Rust expectation validates bindgen output for forward declarations. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `forward_declared_opaque` test case. 

## Important APIs and Data Structures
- Structs: `a`, `b`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 11 lines of expected output; records derive set `Debug`.
