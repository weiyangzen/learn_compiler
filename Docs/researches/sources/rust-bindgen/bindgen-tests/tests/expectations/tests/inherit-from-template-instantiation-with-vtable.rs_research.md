# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inherit-from-template-instantiation-with-vtable.rs

## Purpose
This Rust expectation validates bindgen output for C++ inheritance, template handling. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inherit-from-template-instantiation-with-vtable` test case. 

## Important APIs and Data Structures
- Structs: `BaseWithVtable__bindgen_vtable`, `BaseWithVtable`, `DerivedWithNoVirtualMethods`, `DerivedWithVirtualMethods`, `BaseWithoutVtable`, `DerivedWithVtable__bindgen_vtable`, `DerivedWithVtable`, `DerivedWithoutVtable`
- Impl targets: `Default`
- Public fields: `_phantom_0`, `vtable_`, `t`, `_base`, `u`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
documentation comments and rustbindgen doc directives must remain attached to the intended items; C++ inheritance and vtable layout are sensitive to target ABI and name mangling; template instantiation names and typedef aliases can collide or be emitted in the wrong namespace.

## Test and Build Signals
Contains 169 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`.
