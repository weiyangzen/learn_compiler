# Research: sources/rust/tests/ui/lint/non-snake-case/non-snake-ffi-issue-31924.rs

## Purpose
non-snake-ffi-issue-31924.rs is a check-pass UI test for non_snake_case lint coverage. It exercises non_snake_case, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case
- crate attributes: #![deny(non_snake_case)]
- item attributes: #[no_mangle], #[no_mangle]
- referenced APIs/types: extern
- declared items: fn SparklingGenerationForeignFunctionInterface, struct Foo, impl Foo, fn SparklingGenerationForeignFunctionInterface, fn main

## Control Flow
- Source-level flow centers on FFI declarations, impl placement and method resolution.
- Key declarations encountered by the compiler include fn SparklingGenerationForeignFunctionInterface, struct Foo, impl Foo, fn SparklingGenerationForeignFunctionInterface, fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ check-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
