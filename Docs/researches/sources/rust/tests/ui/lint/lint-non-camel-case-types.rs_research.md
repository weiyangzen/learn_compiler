# Research: sources/rust/tests/ui/lint/lint-non-camel-case-types.rs

## Purpose
lint-non-camel-case-types.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_camel_case_types using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_camel_case_types, dead_code
- crate attributes: #![forbid(non_camel_case_types)], #![allow(dead_code)]
- item attributes: #[repr(C)]
- declared items: struct ONE_TWO_THREE, struct foo, enum foo2, struct foo3, type foo4, enum Foo5, plus 2 more

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include struct ONE_TWO_THREE, struct foo, enum foo2, struct foo3, type foo4, enum Foo5, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR type \`ONE_TWO_THREE\` should have an upper camel case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=9
