# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum_and_vtable_mangling.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum_and_vtable_mangling` test case. 

## Important APIs and Data Structures
- Structs: `C__bindgen_vtable`, `C`
- Enums: `_bindgen_ty_1`
- Constants: `match_`, `whatever_else`
- Public functions/methods: `C_match`
- Impl targets: `Default`
- Public fields: `C_match`, `vtable_`, `i`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; `Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; symbol remapping through `#[link_name]`; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
enum backing type or constant value changes can silently alter ABI expectations; ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation; C++ inheritance and vtable layout are sensitive to target ABI and name mangling.

## Test and Build Signals
Contains 38 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Debug, Copy, Clone`; must parse and type-check extern ABI declarations.
