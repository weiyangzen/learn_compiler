# Research: sources/rust/tests/ui/lint/non-snake-case/no-snake-case-warning-for-field-puns-issue-66362.rs

## Purpose
no-snake-case-warning-for-field-puns-issue-66362.rs is a diagnostic-emitting UI test for non_snake_case lint coverage. It exercises non_snake_case, unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case, unused_variables, dead_code
- crate attributes: #![deny(non_snake_case)], #![allow(unused_variables)], #![allow(dead_code)]
- declared items: enum Foo, fn main

## Control Flow
- Source-level flow centers on match arm evaluation.
- Key declarations encountered by the compiler include enum Foo, fn main.
- The first diagnostic expectation is `//~^ ERROR structure field \`lowerCamelCaseName\` should have a snake case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=4
