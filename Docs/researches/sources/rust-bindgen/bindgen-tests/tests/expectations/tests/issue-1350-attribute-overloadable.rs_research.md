# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1350-attribute-overloadable.rs

## Purpose
This Rust expectation validates bindgen output for regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1350-attribute-overloadable` test case. 

## Important APIs and Data Structures
- Public functions/methods: `my_function`, `my_function1`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies.

## Dependencies
`std::os::raw` C scalar aliases; symbol remapping through `#[link_name]`.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 9 lines of expected output; must parse and type-check extern ABI declarations.
