# Research: sources/rust/tests/ui/lint/lint-non-uppercase-usages.rs

## Purpose
lint-non-uppercase-usages.rs is a check-pass UI test for Rust UI lint coverage. It exercises non_upper_case_globals, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code
- crate attributes: #![allow(dead_code)]
- declared items: use std, const my_static, const LOL, mod my_mod, const INSIDE_MOD, static fooFOO, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, constant/static item handling.
- Key declarations encountered by the compiler include use std, const my_static, const LOL, mod my_mod, const INSIDE_MOD, static fooFOO, plus 2 more.
- The first diagnostic expectation is `//~^ WARN constant \`my_static\` should have an upper case name`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::cell::Cell
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass; //@ run-rustfix
- Expected diagnostics: WARN=3, SUGGESTION=9
