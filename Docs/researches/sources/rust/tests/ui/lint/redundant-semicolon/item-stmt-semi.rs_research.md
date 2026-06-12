# Research: sources/rust/tests/ui/lint/redundant-semicolon/item-stmt-semi.rs

## Purpose
item-stmt-semi.rs is a diagnostic-emitting UI test for redundant semicolon lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: redundant_semicolons
- crate attributes: #![deny(redundant_semicolons)]
- declared items: fn main, fn inner, struct Bar

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main, fn inner, struct Bar.
- The first diagnostic expectation is `fn inner() {}; //~ ERROR unnecessary`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2
