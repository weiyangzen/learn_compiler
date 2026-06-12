# Research: sources/rust/tests/ui/lint/lint-nonstandard-style-unicode-1.rs

## Purpose
lint-nonstandard-style-unicode-1.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_camel_case_types, nonstandard_style using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, non_camel_case_types
- crate attributes: #![allow(dead_code)], #![forbid(non_camel_case_types)]
- referenced APIs/types: Some
- declared items: struct Θχ, struct ヒa, struct χa, struct _ヒb, struct __χa, struct 对__否, plus 2 more

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include struct Θχ, struct ヒa, struct χa, struct _ヒb, struct __χa, struct 对__否, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR type \`χa\` should have an upper camel case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=9
