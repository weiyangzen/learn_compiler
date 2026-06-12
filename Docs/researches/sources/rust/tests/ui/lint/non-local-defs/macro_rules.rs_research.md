# Research: sources/rust/tests/ui/lint/non-local-defs/macro_rules.rs

## Purpose
macro_rules.rs is a check-pass UI test for non_local_definitions lint coverage. It exercises check_pass behavior, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- item attributes: #[macro_export], #[macro_export], #[macro_export]
- referenced APIs/types: extern, macro_rules
- declared items: extern crate non_local_macro, const B, fn main, struct InsideMain, impl InsideMain, fn bar

## Control Flow
- Source-level flow centers on macro expansion, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include extern crate non_local_macro, const B, fn main, struct InsideMain, impl InsideMain, fn bar.
- The first diagnostic expectation is `//~^ WARN non-local \`macro_rules!\` definition`, anchoring the lint flow for this test.

## Dependencies
- extern crates/items: extern crate non_local_macro
- aux-build: non_local_macro.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.
- Sets rustc environment variables through UI directives to exercise environment-dependent diagnostics.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions
- locality detection depends on DefId ownership, nested items, and macro origin tracking

## Test/Build Signals
- UI directives: //@ check-pass; //@ edition:2021; //@ aux-build:non_local_macro.rs; //@ rustc-env:CARGO_CRATE_NAME=non_local_def
- Expected diagnostics: WARN=4
