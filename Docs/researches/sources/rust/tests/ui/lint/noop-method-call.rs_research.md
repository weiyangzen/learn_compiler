# Research: sources/rust/tests/ui/lint/noop-method-call.rs

## Purpose
noop-method-call.rs is a check-pass UI test for Rust UI lint coverage. It exercises unused, noop_method_call, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused
- crate attributes: #![feature(rustc_attrs)], #![allow(unused)]
- item attributes: #[derive(Clone)], #[rustc_diagnostic_item = "other_clone"]
- declared items: use std, use std, struct PlainType, struct CloneType, fn check, fn main, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include use std, use std, struct PlainType, struct CloneType, fn check, fn main, plus 2 more.
- The first diagnostic expectation is `//~^ WARN call to \`.clone()\` on a reference in this situation does nothing`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::borrow::Borrow, use std::ops::Deref
- feature gates: rustc_attrs
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARN=7
