# Research: sources/rust/tests/ui/lint/non-snake-case/lint-non-snake-case-identifiers-suggestion-reserved.rs

## Purpose
lint-non-snake-case-identifiers-suggestion-reserved.rs is a diagnostic-emitting UI test for non_snake_case lint coverage. It exercises non_snake_case, unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, dead_code, non_snake_case
- crate attributes: #![warn(unused)], #![allow(dead_code)], #![deny(non_snake_case)]
- declared items: mod Impl, fn While, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include mod Impl, fn While, fn main.
- The first diagnostic expectation is `//~^ ERROR module \`Impl\` should have a snake case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=4, WARN=2
