# Research: sources/rust/tests/ui/lint/lint-missing-doc-expect.rs

## Purpose
lint-missing-doc-expect.rs is a check-pass UI test for Rust UI lint coverage. It exercises missing_docs, check_pass behavior, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_docs
- item attributes: #[expect(missing_docs)], #[cfg(bin)]
- declared items: fn foo, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn foo, fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ check-pass; //@ revisions: lib bin test_; //@ [lib]compile-flags: --crate-type lib; //@ [bin]compile-flags: --crate-type bin; //@ [test_]compile-flags: --test
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
- Revisioned test; outcomes may differ across named configurations.
