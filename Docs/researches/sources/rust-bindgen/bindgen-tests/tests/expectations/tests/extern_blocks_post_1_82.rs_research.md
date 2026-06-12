# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/extern_blocks_post_1_82.rs

## Purpose
This Rust expectation validates bindgen output for extern ABI. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `extern_blocks_post_1_82` test case. 

## Important APIs and Data Structures
- Public functions/methods: `cool_function`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 7 lines of expected output; must parse and type-check extern ABI declarations.
