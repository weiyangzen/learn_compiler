# Research: sources/rust/tests/ui/lint/lint-shorthand-field.rs

## Purpose
lint-shorthand-field.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises nonstandard_style, unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: nonstandard_style, unused_variables, unused_mut, non_shorthand_field_patterns
- crate attributes: #![allow(nonstandard_style, unused_variables, unused_mut)], #![deny(non_shorthand_field_patterns)]
- declared items: struct Foo, fn main, const x, struct Bar, struct x, struct Bar, plus 2 more

## Control Flow
- Source-level flow centers on match arm evaluation, constant/static item handling.
- Key declarations encountered by the compiler include struct Foo, fn main, const x, struct Bar, struct x, struct Bar, plus 2 more.
- The first diagnostic expectation is `x: x, //~ ERROR the \`x:\` in this pattern is redundant`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ run-rustfix
- Expected diagnostics: ERROR=5
