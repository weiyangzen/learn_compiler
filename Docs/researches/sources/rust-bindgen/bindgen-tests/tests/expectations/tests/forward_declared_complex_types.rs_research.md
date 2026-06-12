# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/forward_declared_complex_types.rs

## Purpose
This Rust expectation validates bindgen output for forward declarations. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `forward_declared_complex_types` test case. 

## Important APIs and Data Structures
- Structs: `Foo_empty`, `Foo`, `Bar`, `Union`, `Quux`
- Public functions/methods: `baz_struct`, `baz_union`, `baz_class`
- Impl targets: `Default`
- Public fields: `_address`, `f`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; `Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; symbol remapping through `#[link_name]`; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation; forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 58 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`, `Debug`, `Debug, Copy, Clone`; must parse and type-check extern ABI declarations.
