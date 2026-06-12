# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inherit_typedef.rs

## Purpose
This Rust expectation validates bindgen output for C++ inheritance. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inherit_typedef` test case. 

## Important APIs and Data Structures
- Structs: `Foo`, `Bar`
- Type aliases: `TypedefedFoo`
- Public fields: `_address`

## Control Flow
compile-time `const` blocks assert sizes, alignments, and field offsets; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::mem` layout and initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift.

## Risks
C++ inheritance and vtable layout are sensitive to target ABI and name mangling.

## Test and Build Signals
Contains 22 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`.
