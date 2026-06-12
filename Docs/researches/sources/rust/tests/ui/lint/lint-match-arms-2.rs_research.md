# Research: sources/rust/tests/ui/lint/lint-match-arms-2.rs

## Purpose
lint-match-arms-2.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_snake_case, unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, non_snake_case, bindings_with_variant_name, irrefutable_let_patterns
- crate attributes: #![allow(unused, non_snake_case)]
- item attributes: #[allow(bindings_with_variant_name, irrefutable_let_patterns)], #[deny(bindings_with_variant_name)], #[deny(irrefutable_let_patterns)]
- declared items: enum E, fn foo, fn main

## Control Flow
- Source-level flow centers on match arm evaluation.
- Key declarations encountered by the compiler include enum E, fn foo, fn main.
- The first diagnostic expectation is `//~^ ERROR pattern binding \`A\` is named the same as one of the variants of the type \`E\``, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2
