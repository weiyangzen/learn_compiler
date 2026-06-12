# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/field-visibility.rs

## Purpose
This Rust expectation validates bindgen output for field naming and visibility. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `field-visibility` test case. 

## Important APIs and Data Structures
- Structs: `__BindgenBitfieldUnit`, `my_struct1`, `my_struct2`
- Public functions/methods: `get_bit`, `set_bit`, `get`, `set`, `a`, `set_a`, `new_bitfield_1`
- Impl targets: `__BindgenBitfieldUnit<Storage>`, `__BindgenBitfieldUnit<`, `my_struct1`, `my_struct2`
- Public fields: `_bindgen_align`, `_bitfield_1`, `__bindgen_padding_0`

## Control Flow
compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; bindgen bitfield storage helper; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
documentation comments and rustbindgen doc directives must remain attached to the intended items; bitfield storage order and accessor offsets are target-sensitive; explicit padding fields can become stale if clang layout computation changes.

## Test and Build Signals
Contains 640 lines of expected output; has compile-time layout assertions; records derive set `Copy, Clone, Debug, Default, Eq, Hash, Ord, PartialEq, PartialOrd`, `Debug, Default, Copy, Clone`.
