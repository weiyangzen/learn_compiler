# Research: sources/rust/tests/ui/lint/lint-missing-copy-implementations.rs

## Purpose
lint-missing-copy-implementations.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_copy_implementations using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_copy_implementations
- crate attributes: #![deny(missing_copy_implementations)]
- declared items: mod inner, struct Foo, fn foo, fn main

## Control Flow
- Source-level flow centers on impl placement and method resolution.
- Key declarations encountered by the compiler include mod inner, struct Foo, fn foo, fn main.
- The first diagnostic expectation is `pub struct Foo { //~ ERROR type could implement \`Copy\`; consider adding \`impl Copy\``, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
