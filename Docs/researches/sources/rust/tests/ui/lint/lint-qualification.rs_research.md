# Research: sources/rust/tests/ui/lint/lint-qualification.rs

## Purpose
lint-qualification.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, unused_imports, unused_qualifications, deprecated using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_qualifications, unused_imports, deprecated, dead_code
- crate attributes: #![deny(unused_qualifications)], #![deny(unused_imports)], #![allow(deprecated, dead_code)]
- referenced APIs/types: Vec, Result, Ok, macro_rules
- declared items: mod foo, fn bar, fn main, use foo, use std, mod conflicting_names, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs.
- Key declarations encountered by the compiler include mod foo, fn bar, fn main, use foo, use std, mod conflicting_names, plus 2 more.
- The first diagnostic expectation is `foo::bar(); //~ ERROR: unnecessary qualification`, anchoring the lint flow for this test.

## Dependencies
- imports: use foo::bar, use std::fmt
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ edition: 2015; //@ run-rustfix
- Expected diagnostics: ERROR=7
