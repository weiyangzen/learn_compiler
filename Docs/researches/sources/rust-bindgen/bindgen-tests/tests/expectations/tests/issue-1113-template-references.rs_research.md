# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1113-template-references.rs

## Purpose
This Rust expectation validates bindgen output for template handling, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1113-template-references` test case. 

## Important APIs and Data Structures
- Structs: `Entry`, `nsBaseHashtable`, `nsBaseHashtable_EntryPtr`
- Impl targets: `Default`
- Public fields: `_phantom_0`, `_phantom_1`, `_base`, `mData`, `_address`, `mEntry`, `mExistingEntry`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
template instantiation names and typedef aliases can collide or be emitted in the wrong namespace.

## Test and Build Signals
Contains 41 lines of expected output; records derive set `Debug, Copy, Clone`, `Debug, Default, Copy, Clone`.
