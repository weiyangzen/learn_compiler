# Research: sources/rust/tests/ui/lint/lint-renamed.rs

## Purpose
lint-renamed.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: bare_trait_object, unused
- item attributes: #[deny(bare_trait_object)], #[deny(unused)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `//~^ WARN lint \`bare_trait_object\` has been renamed to \`bare_trait_objects\``, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: WARN=1, ERROR=1
