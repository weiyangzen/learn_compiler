# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/forward-declaration-autoptr.rs

## Purpose
This Rust expectation validates bindgen output for forward declarations. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `forward-declaration-autoptr` test case. 

## Important APIs and Data Structures
- Structs: `Foo`, `RefPtr`, `Bar`
- Impl targets: `Default`
- Public fields: `_phantom_0`, `m_inner`, `m_member`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift.

## Risks
forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 50 lines of expected output; has compile-time layout assertions; records derive set `Debug`, `Debug, Copy, Clone`.
