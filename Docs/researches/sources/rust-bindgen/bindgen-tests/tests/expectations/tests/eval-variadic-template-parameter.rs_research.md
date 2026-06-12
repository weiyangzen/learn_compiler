# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/eval-variadic-template-parameter.rs

## Purpose
This Rust expectation validates bindgen output for template handling, constant evaluation. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `eval-variadic-template-parameter` test case. 

## Important APIs and Data Structures
- Structs: `B`
- Public fields: `_address`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
template instantiation names and typedef aliases can collide or be emitted in the wrong namespace.

## Test and Build Signals
Contains 6 lines of expected output; records derive set `Debug, Default, Copy, Clone`.
