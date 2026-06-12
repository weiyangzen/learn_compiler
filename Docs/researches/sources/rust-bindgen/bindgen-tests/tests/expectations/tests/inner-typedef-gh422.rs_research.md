# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inner-typedef-gh422.rs

## Purpose
This Rust expectation validates bindgen output for bindgen expectation output. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inner-typedef-gh422` test case. 

## Important APIs and Data Structures
- Structs: `Foo`, `Foo_InnerType`, `InnerType`
- Type aliases: `Bar`
- Public functions/methods: `func`
- Impl targets: `Default`
- Public fields: `_address`, `_phantom_0`, `t`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; `std::marker` phantom or marker types; symbol remapping through `#[link_name]`; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 31 lines of expected output; records derive set `Debug, Default, Copy, Clone`, `Debug, Copy, Clone`; must parse and type-check extern ABI declarations.
