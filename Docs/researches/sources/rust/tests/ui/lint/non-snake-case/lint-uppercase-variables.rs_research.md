# Research: sources/rust/tests/ui/lint/non-snake-case/lint-uppercase-variables.rs

## Purpose
lint-uppercase-variables.rs is a diagnostic-emitting UI test for non_snake_case lint coverage. It exercises non_snake_case, unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, dead_code, non_snake_case
- crate attributes: #![warn(unused)], #![allow(dead_code)], #![deny(non_snake_case)]
- declared items: mod foo, enum Foo, struct Something, fn test, fn main, fn in_param

## Control Flow
- Source-level flow centers on macro expansion, match arm evaluation.
- Key declarations encountered by the compiler include mod foo, enum Foo, struct Something, fn test, fn main, fn in_param.
- The first diagnostic expectation is `X: usize //~ ERROR structure field \`X\` should have a snake case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ ignore-parallel-frontend `note`s on different source lines
- Expected diagnostics: ERROR=10, WARN=3
