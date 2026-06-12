# Research: sources/rust/tests/ui/lint/lint-non-uppercase-trait-assoc-const.rs

## Purpose
lint-non-uppercase-trait-assoc-const.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_upper_case_globals using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_upper_case_globals
- crate attributes: #![deny(non_upper_case_globals)]
- declared items: trait Trait, const item, struct Foo, impl Trait, const item, fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include trait Trait, const item, struct Foo, impl Trait, const item, fn main.
- The first diagnostic expectation is `//~^ ERROR associated constant \`item\` should have an upper case name [non_upper_case_globals]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
