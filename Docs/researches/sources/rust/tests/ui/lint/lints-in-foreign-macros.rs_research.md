# Research: sources/rust/tests/ui/lint/lints-in-foreign-macros.rs

## Purpose
lints-in-foreign-macros.rs is a check-pass UI test for Rust UI lint coverage. It exercises missing_docs, unused, unused_imports, check_pass behavior, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_imports, missing_docs
- crate attributes: #![warn(unused_imports)] //~ WARN missing documentation for the crate [missing_docs], #![warn(missing_docs)]
- item attributes: #[macro_use]
- referenced APIs/types: extern, macro_rules
- declared items: extern crate lints_in_foreign_macros, mod a, mod b, mod c, mod d, fn main

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs.
- Key declarations encountered by the compiler include extern crate lints_in_foreign_macros, mod a, mod b, mod c, mod d, fn main.
- The first diagnostic expectation is `#![warn(unused_imports)] //~ WARN missing documentation for the crate [missing_docs]`, anchoring the lint flow for this test.

## Dependencies
- extern crates/items: extern crate lints_in_foreign_macros
- aux-build: lints-in-foreign-macros.rs
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- UI directives: //@ aux-build:lints-in-foreign-macros.rs; //@ check-pass
- Expected diagnostics: WARN=6
