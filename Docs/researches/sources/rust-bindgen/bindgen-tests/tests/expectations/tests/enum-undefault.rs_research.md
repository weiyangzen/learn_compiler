# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-undefault.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-undefault` test case. 

## Important APIs and Data Structures
- Enums: `Foo`
- Type aliases: `Neg`
- Constants: `Neg_MinusOne`, `Neg_One`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations.

## Test and Build Signals
Contains 10 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
