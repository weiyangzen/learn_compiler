# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/func_ptr_in_struct.rs

## Purpose
This Rust expectation validates bindgen output for function signatures. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `func_ptr_in_struct` test case. 

## Important APIs and Data Structures
- Structs: `Foo`
- Enums: `baz`
- Public fields: `bar`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `Option` nullable function pointer encoding; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 19 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Debug, Default, Copy, Clone, Hash, PartialEq, Eq`; must parse and type-check extern ABI declarations.
