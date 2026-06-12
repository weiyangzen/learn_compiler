# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/forward-inherit-struct-with-fields.rs

## Purpose
This Rust expectation validates bindgen output for field naming and visibility, forward declarations, C++ inheritance. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `forward-inherit-struct-with-fields` test case. 

## Important APIs and Data Structures
- Structs: `js_RootedBase`, `Rooted`
- Impl targets: `Default`
- Public fields: `_phantom_0`, `foo`, `next`, `_base`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
forward declarations risk mismatching opaque handles with later concrete definitions; C++ inheritance and vtable layout are sensitive to target ABI and name mangling.

## Test and Build Signals
Contains 32 lines of expected output; records derive set `Debug, Copy, Clone`.
