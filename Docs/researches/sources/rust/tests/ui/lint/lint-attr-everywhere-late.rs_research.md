# Research: sources/rust/tests/ui/lint/lint-attr-everywhere-late.rs

## Purpose
lint-attr-everywhere-late.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_docs, non_snake_case, warnings, overflowing_literals using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case, overflowing_literals, missing_docs, dyn_drop, enum_intrinsics_non_enums, clashing_extern_declarations
- crate attributes: #![allow(, #![deny(missing_docs)], #![deny(missing_docs)], #![deny(missing_docs)], #![deny(missing_docs)], #![deny(dyn_drop)], plus 3 more
- item attributes: #[deny(missing_docs)], #[deny(missing_docs)], #[deny(missing_docs)], #[deny(missing_docs)], #[deny(missing_docs)], #[deny(missing_docs)], plus 6 more
- referenced APIs/types: Box, discriminant, extern
- declared items: extern crate core, use core, fn missing_docs_allowed, fn dyn_drop_allowed, fn verify_no_warnings, mod clashing_extern_allowed, plus 2 more

## Control Flow
- Source-level flow centers on match arm evaluation, looping/control-flow constructs, FFI declarations, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include extern crate core, use core, fn missing_docs_allowed, fn dyn_drop_allowed, fn verify_no_warnings, mod clashing_extern_allowed, plus 2 more.
- The first diagnostic expectation is `pub type MissingDocType = i32; //~ ERROR missing documentation for a type alias`, anchoring the lint flow for this test.

## Dependencies
- imports: use core::mem::{Discriminant, discriminant}
- extern crates/items: extern crate core
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=32
