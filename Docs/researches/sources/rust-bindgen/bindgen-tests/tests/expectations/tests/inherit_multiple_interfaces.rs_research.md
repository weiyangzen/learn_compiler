# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inherit_multiple_interfaces.rs

## Purpose
This Rust expectation validates bindgen output for C++ inheritance. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inherit_multiple_interfaces` test case. 

## Important APIs and Data Structures
- Structs: `A__bindgen_vtable`, `A`, `B__bindgen_vtable`, `B`, `C`
- Impl targets: `Default`
- Public fields: `vtable_`, `member`, `member2`, `_base`, `_base_1`, `member3`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
C++ inheritance and vtable layout are sensitive to target ABI and name mangling.

## Test and Build Signals
Contains 69 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`.
