# Research: sources/rust/tests/ui/lint/lint-struct-necessary.rs

## Purpose
lint-struct-necessary.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, unused_parens using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, unused_parens
- crate attributes: #![allow(dead_code)], #![deny(unused_parens)]
- declared items: enum State, struct Foo, fn main

## Control Flow
- Source-level flow centers on match arm evaluation.
- Key declarations encountered by the compiler include enum State, struct Foo, fn main.
- The first diagnostic expectation is `//~^ ERROR unnecessary parentheses around \`match\` scrutinee expression`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
