# Research: sources/rust/tests/ui/lint/non-local-defs/generics.rs

## Purpose
generics.rs is a check-pass UI test for non_local_definitions lint coverage. It exercises check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- item attributes: #[derive(Debug)], #[derive(Debug)], #[derive(Debug, Default)]
- referenced APIs/types: Vec
- declared items: trait Global, fn main, trait Local, impl, trait Uto7, trait Uto8, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include trait Global, fn main, trait Local, impl, trait Uto7, trait Uto8, plus 2 more.
- The first diagnostic expectation is `//~^ WARN non-local \`impl\` definition`, anchoring the lint flow for this test.

## Dependencies
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- locality detection depends on DefId ownership, nested items, and macro origin tracking

## Test/Build Signals
- UI directives: //@ check-pass; //@ edition:2021
- Expected diagnostics: WARN=3
