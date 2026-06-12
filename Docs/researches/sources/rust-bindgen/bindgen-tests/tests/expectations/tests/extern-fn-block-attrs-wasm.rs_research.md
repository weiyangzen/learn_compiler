# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/extern-fn-block-attrs-wasm.rs

## Purpose
This Rust expectation validates bindgen output for extern ABI. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `extern-fn-block-attrs-wasm` test case. It includes target-specific WebAssembly ABI attributes.

## Important APIs and Data Structures
- Public functions/methods: `test_function`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 6 lines of expected output; must parse and type-check extern ABI declarations.
