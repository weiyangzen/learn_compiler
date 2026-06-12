# Research: sources/rust/tests/ui/lint/lint_pre_expansion_extern_module_aux.rs

## Purpose
lint_pre_expansion_extern_module_aux.rs is a check/pass-style UI test for Rust UI lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: extern
- declared items: fn try

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn try.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ ignore-auxiliary (used by `./lint-pre-expansion-extern-module.rs`)
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
