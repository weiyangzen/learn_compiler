# Research: sources/rust/tests/ui/lint/lint-lowercase-static-const-pattern.rs

## Purpose
lint-lowercase-static-const-pattern.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_upper_case_globals using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, non_upper_case_globals
- crate attributes: #![allow(dead_code)], #![deny(non_upper_case_globals)]
- item attributes: #[allow(non_upper_case_globals)], #[allow(non_upper_case_globals)]
- declared items: const a, fn f, mod m, const aha, fn g, use self, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, match arm evaluation, constant/static item handling.
- Key declarations encountered by the compiler include const a, fn f, mod m, const aha, fn g, use self, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR constant in pattern \`a\` should have an upper case name`, anchoring the lint flow for this test.

## Dependencies
- imports: use self::m::aha, use self::n::OKAY as not_okay

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3
