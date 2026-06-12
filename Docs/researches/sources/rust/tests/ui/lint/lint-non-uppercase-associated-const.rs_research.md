# Research: sources/rust/tests/ui/lint/lint-non-uppercase-associated-const.rs

## Purpose
lint-non-uppercase-associated-const.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_upper_case_globals using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_upper_case_globals, dead_code
- crate attributes: #![deny(non_upper_case_globals)], #![allow(dead_code)]
- declared items: struct Foo, impl Foo, const not_upper, fn main

## Control Flow
- Source-level flow centers on impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include struct Foo, impl Foo, const not_upper, fn main.
- The first diagnostic expectation is `//~^^ ERROR associated constant \`not_upper\` should have an upper case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
