# Research: sources/rust/tests/ui/lint/lint_map_unit_fn.rs

## Purpose
lint_map_unit_fn.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises map_unit_fn using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: map_unit_fn
- crate attributes: #![deny(map_unit_fn)]
- referenced APIs/types: Vec
- declared items: fn foo, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn foo, fn main.
- The first diagnostic expectation is `//~^ ERROR \`Iterator::map\` call that discard the iterator's values`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=3
