# Research: sources/rust/tests/ui/lint/lint-strict-provenance-fuzzy-casts.rs

## Purpose
lint-strict-provenance-fuzzy-casts.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises fuzzy_provenance_casts using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: fuzzy_provenance_casts
- crate attributes: #![feature(strict_provenance_lints)], #![deny(fuzzy_provenance_casts)]
- declared items: fn main

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `//~^ ERROR strict provenance disallows casting integer \`usize\` to pointer \`*const u8\``, anchoring the lint flow for this test.

## Dependencies
- feature gates: strict_provenance_lints

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
