# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inner_template_self.rs

## Purpose
This Rust expectation validates bindgen output for template handling. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inner_template_self` test case. 

## Important APIs and Data Structures
- Structs: `LinkedList`, `InstantiateIt`
- Impl targets: `Default`
- Public fields: `next`, `prev`, `m_list`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift.

## Risks
template instantiation names and typedef aliases can collide or be emitted in the wrong namespace.

## Test and Build Signals
Contains 47 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`.
