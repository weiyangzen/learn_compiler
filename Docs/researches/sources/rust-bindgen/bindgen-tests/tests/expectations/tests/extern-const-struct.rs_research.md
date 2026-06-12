# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/extern-const-struct.rs

## Purpose
This Rust expectation validates bindgen output for extern ABI. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `extern-const-struct` test case. 

## Important APIs and Data Structures
- Structs: `nsFoo`
- Impl targets: `Default`
- Public fields: `details`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; `Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets.

## Dependencies
`std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 24 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`; must parse and type-check extern ABI declarations.
