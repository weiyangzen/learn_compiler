# Research: sources/rust/tests/ui/lint/lint-removed.rs

## Purpose
lint-removed.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, renamed_and_removed_lints using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: raw_pointer_derive, unused_variables
- item attributes: #[deny(raw_pointer_derive)] //~ WARN `raw_pointer_derive` has been removed, #[deny(unused_variables)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `#[deny(raw_pointer_derive)] //~ WARN \`raw_pointer_derive\` has been removed`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: WARN=1, ERROR=1
