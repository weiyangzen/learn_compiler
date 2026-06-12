# Research: sources/rust/tests/ui/lint/non-snake-case/lint-non-snake-case-modules.rs

## Purpose
lint-non-snake-case-modules.rs is a diagnostic-emitting UI test for non_snake_case lint coverage. It exercises non_snake_case using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case, dead_code
- crate attributes: #![deny(non_snake_case)], #![allow(dead_code)]
- declared items: mod FooBar, struct S, fn f, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include mod FooBar, struct S, fn f, fn main.
- The first diagnostic expectation is `mod FooBar { //~ ERROR module \`FooBar\` should have a snake case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
