# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/fit-macro-constant-types-signed.rs

## Purpose
This Rust expectation validates bindgen output for macro constant typing. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `fit-macro-constant-types-signed` test case. 

## Important APIs and Data Structures
- Constants: `N0`, `N1`, `N2`, `N_1`, `N_2`, `MAX_U16`, `MAX_I16`, `MAX_I16_Plus1`, `MAX_U16_Plus1`, `MAX_I16_Minus1`, `MAX_U16_Minus1`, `MIN_U16`, `MIN_I16`, `MIN_U16_Plus1`, `MIN_I16_Plus1`, `MIN_U16_Minus1`, `MIN_I16_Minus1`, `MAX_U32`, plus 13 more.
- Public functions/methods: `foo`, `bar`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 48 lines of expected output; must parse and type-check extern ABI declarations.
