# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inline_namespace_no_ns_enabled.rs

## Purpose
This Rust expectation validates bindgen output for inline functions or namespaces. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inline_namespace_no_ns_enabled` test case. 

## Important APIs and Data Structures
- Structs: `std_basic_string`, `std_basic_string_Alloc_hider`, `std_basic_string__bindgen_ty_1`
- Impl targets: `Default`
- Public fields: `_phantom_0`, `hider`, `length`, `__bindgen_anon_1`, `storage`, `inline_storage`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
inline namespace flattening can change public Rust paths and symbol names.

## Test and Build Signals
Contains 47 lines of expected output; records derive set `Debug`, `Debug, Copy, Clone`.
