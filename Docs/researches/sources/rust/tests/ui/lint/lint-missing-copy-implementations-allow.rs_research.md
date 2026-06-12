# Research: sources/rust/tests/ui/lint/lint-missing-copy-implementations-allow.rs

## Purpose
lint-missing-copy-implementations-allow.rs is a check-pass UI test for Rust UI lint coverage. It exercises missing_copy_implementations, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_copy_implementations
- crate attributes: #![deny(missing_copy_implementations)]
- referenced APIs/types: Option
- declared items: struct MyIterator, impl Iterator, type Item, fn next, struct Handle, struct Handle2, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include struct MyIterator, impl Iterator, type Item, fn next, struct Handle, struct Handle2, plus 2 more.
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
