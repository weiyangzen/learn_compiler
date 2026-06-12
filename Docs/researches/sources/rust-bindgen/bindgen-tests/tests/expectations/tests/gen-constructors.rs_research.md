# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/gen-constructors.rs

## Purpose
This Rust expectation validates bindgen output for constructor emission. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `gen-constructors` test case. 

## Important APIs and Data Structures
- Structs: `Foo`
- Public functions/methods: `Foo_Foo`
- Impl targets: `Foo`
- Public fields: `_address`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; symbol remapping through `#[link_name]`; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 23 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`; must parse and type-check extern ABI declarations.
