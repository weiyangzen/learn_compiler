# Research: sources/rust-clippy/tests/ui/inherent_to_string.rs

## Purpose
This Rust UI test records Clippy/compiler behavior for the `inherent_to_string` scenario. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Functions: to_string, to_str, fmt, main
- Structs: A, B, C, D, E, F, G, H, I, J
- Traits: FalsePositive
- Impl blocks: A, B, C, fmt::Display for C, FalsePositive for D, E, F, G
- API families used: format!/println!/write! family, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(improper_ctypes_definitions)]
- Imports: std::fmt

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.

## Risks
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 132 lines, 2385 bytes.
- Lint levels are declared with crate attributes, including #![allow(improper_ctypes_definitions)].
- Inline comments mark expected behavior, including: Should be detected; emit warning; Should not be detected as it does not match the function signature; Should not be detected as it is a free function; Should not be detected, wrong return type; Should be detected and emit error as C also implements Display; Should not be detected, as it is a trait function.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
