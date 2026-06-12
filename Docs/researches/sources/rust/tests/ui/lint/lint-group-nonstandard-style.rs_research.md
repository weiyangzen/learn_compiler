# Research: sources/rust/tests/ui/lint/lint-group-nonstandard-style.rs

## Purpose
lint-group-nonstandard-style.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises nonstandard_style using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: nonstandard_style, dead_code
- crate attributes: #![deny(nonstandard_style)], #![allow(dead_code)], #![warn(nonstandard_style)]
- item attributes: #[allow(nonstandard_style)], #[forbid(nonstandard_style)]
- declared items: fn CamelCase, mod test, fn CamelCase, mod bad, fn CamelCase, static bad, plus 2 more

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include fn CamelCase, mod test, fn CamelCase, mod bad, fn CamelCase, static bad, plus 2 more.
- The first diagnostic expectation is `fn CamelCase() {} //~ ERROR should have a snake`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3, WARN=2
