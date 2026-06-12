# Research: sources/rust/tests/ui/lint/redundant-semicolon/suggest-remove-semi-in-macro-expansion-issue-142143.rs

## Purpose
suggest-remove-semi-in-macro-expansion-issue-142143.rs is a diagnostic-emitting UI test for redundant semicolon lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: redundant_semicolons, bad_style
- crate attributes: #![deny(redundant_semicolons)]
- referenced APIs/types: macro_rules
- declared items: fn main

## Control Flow
- Source-level flow centers on macro expansion.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `($stmt:stmt) => { #[allow(bad_style)] $stmt } //~ ERROR unnecessary trailing semicolon [redundant_semicolons]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- Expected diagnostics: ERROR=1
