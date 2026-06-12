# Research: sources/rust/tests/ui/lint/overflowing-literals-valid.rs

## Purpose
overflowing-literals-valid.rs is a run-pass UI test for Rust UI lint coverage. It exercises overflowing_literals, run_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: overflowing_literals
- crate attributes: #![deny(overflowing_literals)]
- declared items: fn main

## Control Flow
- Source-level flow centers on macro expansion.
- Key declarations encountered by the compiler include fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ run-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
