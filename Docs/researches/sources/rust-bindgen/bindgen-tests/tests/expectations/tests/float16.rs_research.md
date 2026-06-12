# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/float16.rs

## Purpose
This Rust expectation validates bindgen output for floating type mapping. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `float16` test case. 

## Important APIs and Data Structures
- Structs: `__BindgenFloat16`, `Test__Float16`, `Test__Float16Ref`
- Impl targets: `Default`
- Public fields: `f`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; `Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 44 lines of expected output; has compile-time layout assertions; records derive set `PartialEq, Copy, Clone, Hash, Debug, Default`, `Debug, Default, Copy, Clone, PartialEq`, `Debug, Copy, Clone, Hash, PartialEq, Eq`; must parse and type-check extern ABI declarations.
