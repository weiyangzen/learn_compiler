# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/func_with_func_ptr_arg.rs

## Purpose
This Rust expectation validates bindgen output for function signatures. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `func_with_func_ptr_arg` test case. 

## Important APIs and Data Structures
- Public functions/methods: `foo`, `bar`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies.

## Dependencies
`std::os::raw` C scalar aliases; `Option` nullable function pointer encoding.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 14 lines of expected output; must parse and type-check extern ABI declarations.
