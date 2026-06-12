# Research: sources/rust/tests/ui/lint/lint-unknown-feature-default.rs

## Purpose
lint-unknown-feature-default.rs is a check-pass UI test for Rust UI lint coverage. It exercises unused, stable_features, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: stable_features
- crate attributes: #![allow(stable_features)], #![feature(rust1)]
- declared items: fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- feature gates: rust1

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ check-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
