# Research: sources/rust/tests/ui/lint/lint-lowercase-static-const-pattern-rename.rs

## Purpose
lint-lowercase-static-const-pattern-rename.rs is a check-pass UI test for Rust UI lint coverage. It exercises non_upper_case_globals, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_upper_case_globals
- crate attributes: #![deny(non_upper_case_globals)]
- item attributes: #[allow(non_upper_case_globals)]
- declared items: const A, fn f, mod m, const aha, fn g, use self, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, match arm evaluation, looping/control-flow constructs, constant/static item handling.
- Key declarations encountered by the compiler include const A, fn f, mod m, const aha, fn g, use self, plus 2 more.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- imports: use self::m::aha as AHA

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ check-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
