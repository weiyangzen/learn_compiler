# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1076-unnamed-bitfield-alignment.rs

## Purpose
This Rust expectation validates bindgen output for field naming and visibility, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1076-unnamed-bitfield-alignment` test case. 

## Important APIs and Data Structures
- Structs: `__BindgenBitfieldUnit`, `S1`
- Public functions/methods: `get_bit`, `set_bit`, `get`, `set`, `new_bitfield_1`
- Impl targets: `__BindgenBitfieldUnit<Storage>`, `__BindgenBitfieldUnit<`, `S1`
- Public fields: `_bitfield_1`

## Control Flow
compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; bindgen bitfield storage helper; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
documentation comments and rustbindgen doc directives must remain attached to the intended items; bitfield storage order and accessor offsets are target-sensitive.

## Test and Build Signals
Contains 525 lines of expected output; has compile-time layout assertions; records derive set `Copy, Clone, Debug, Default, Eq, Hash, Ord, PartialEq, PartialOrd`, `Debug, Default, Copy, Clone`.
