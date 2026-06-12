# Research: sources/rust/tests/ui/lint/lint-match-arms.rs

## Purpose
lint-match-arms.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_variables
- item attributes: #[deny(unused_variables)], #[deny(unused_variables)], #[allow(unused_variables)]
- declared items: fn deny_on_arm, fn allow_on_arm, fn main

## Control Flow
- Source-level flow centers on match arm evaluation.
- Key declarations encountered by the compiler include fn deny_on_arm, fn allow_on_arm, fn main.
- The first diagnostic expectation is `//~^ NOTE the lint level is defined here`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: NOTE=1, ERROR=1
