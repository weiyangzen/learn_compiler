# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/function-typedef-stdcall.rs

## Purpose
This Rust expectation validates bindgen output for function signatures. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `function-typedef-stdcall` test case. It covers Windows/stdcall function pointer ABI spelling.

## Important APIs and Data Structures
- Type aliases: `PFN_VIGEM_X360_NOTIFICATION`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `Option` nullable function pointer encoding.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 11 lines of expected output; must parse and type-check extern ABI declarations.
