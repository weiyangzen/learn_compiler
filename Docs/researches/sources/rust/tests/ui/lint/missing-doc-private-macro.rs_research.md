# Research: sources/rust/tests/ui/lint/missing-doc-private-macro.rs

## Purpose
missing-doc-private-macro.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_docs using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_docs
- crate attributes: #![deny(missing_docs)], #![feature(decl_macro)]
- item attributes: #[macro_export]
- referenced APIs/types: macro_rules
- declared items: mod submodule, fn main

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs.
- Key declarations encountered by the compiler include mod submodule, fn main.
- The first diagnostic expectation is `//~^ ERROR missing documentation for a macro`, anchoring the lint flow for this test.

## Dependencies
- feature gates: decl_macro

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- Expected diagnostics: ERROR=2
