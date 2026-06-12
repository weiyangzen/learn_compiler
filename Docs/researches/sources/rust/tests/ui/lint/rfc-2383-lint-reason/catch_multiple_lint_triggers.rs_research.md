# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/catch_multiple_lint_triggers.rs

## Purpose
catch_multiple_lint_triggers.rs is a check-pass UI test for lint expectation reason coverage. It exercises unused, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, unused_variables, unused_mut, while_true
- crate attributes: #![warn(unused)]
- item attributes: #[expect(unused_variables)], #[expect(unused_mut)], #[expect(while_true)]
- declared items: fn check_multiple_lints_1, fn check_multiple_lints_2, fn check_multiple_lints_3, fn main

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs.
- Key declarations encountered by the compiler include fn check_multiple_lints_1, fn check_multiple_lints_2, fn check_multiple_lints_3, fn main.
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
