# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/flexarray.rs

## Purpose
This Rust expectation validates bindgen output for flexible array layout. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `flexarray` test case. 

## Important APIs and Data Structures
- Structs: `__IncompleteArrayField`, `flexarray`, `flexarray_zero`, `flexarray_template`, `flexarray_ref`, `flexarray_bogus_zero_fam`, `flexarray_align`
- Public functions/methods: `as_ptr`, `as_mut_ptr`, `layout`, `fixed`, `fixed_mut`
- Impl targets: `__IncompleteArrayField<T>`, `flexarray<`, `flexarray_zero<`, `flexarray_template<T`, `Default`, `flexarray_bogus_zero_fam<`, `flexarray_align<`
- Public fields: `count`, `data`, `_phantom_0`, `things`, `data1`, `data2`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; bindgen incomplete-array helper; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
documentation comments and rustbindgen doc directives must remain attached to the intended items.

## Test and Build Signals
Contains 555 lines of expected output; has compile-time layout assertions; records derive set `Default`, `Debug, Default`, `Debug`, `Debug, Copy, Clone`.
