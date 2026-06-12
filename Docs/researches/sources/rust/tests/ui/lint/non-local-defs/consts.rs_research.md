# Research: sources/rust/tests/ui/lint/non-local-defs/consts.rs

## Purpose
consts.rs is a check-pass UI test for non_local_definitions lint coverage. It exercises check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- declared items: struct Test, trait Uto, const Z, trait Uto1, impl Uto1, impl Uto, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include struct Test, trait Uto, const Z, trait Uto1, impl Uto1, impl Uto, plus 2 more.
- The first diagnostic expectation is `//~^ WARN non-local \`impl\` definition`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Sets rustc environment variables through UI directives to exercise environment-dependent diagnostics.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- locality detection depends on DefId ownership, nested items, and macro origin tracking

## Test/Build Signals
- UI directives: //@ check-pass; //@ edition:2021; //@ rustc-env:CARGO_CRATE_NAME=non_local_def
- Expected diagnostics: WARN=9
