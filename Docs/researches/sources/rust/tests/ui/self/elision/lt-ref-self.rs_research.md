# Research: sources/rust/tests/ui/self/elision/lt-ref-self.rs

## Purpose
`lt-ref-self.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, impl `Struct<'a>`, fn `ref_self`, fn `ref_Self`, fn `box_ref_Self`, fn `pin_ref_Self`. It is driven by //@ run-rustfix, and its inline markers indicate a compile-fail or diagnostic-shape signal with 6 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `struct` `Struct` declared as `struct Struct<'a> {`
- line 10: `impl` `Struct<'a>` declared as `impl<'a> Struct<'a> {`
- line 13: `fn` `ref_self` declared as `fn ref_self(&self, f: &u32) -> &u32 {`
- line 20: `fn` `ref_Self` declared as `fn ref_Self(self: &Self, f: &u32) -> &u32 {`
- line 25: `fn` `box_ref_Self` declared as `fn box_ref_Self(self: Box<&Self>, f: &u32) -> &u32 {`
- line 30: `fn` `pin_ref_Self` declared as `fn pin_ref_Self(self: Pin<&Self>, f: &u32) -> &u32 {`
- line 35: `fn` `box_box_ref_Self` declared as `fn box_box_ref_Self(self: Box<Box<&Self>>, f: &u32) -> &u32 {`
- line 40: `fn` `box_pin_Self` declared as `fn box_pin_Self(self: Box<Pin<&Self>>, f: &u32) -> &u32 {`
- line 46: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ run-rustfix`
- line 2: `#![allow(non_snake_case, dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/lt-ref-self.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 46 line(s); detected named item count: 9.
- Inline diagnostic expectations: 6 marker(s).
- Compiletest directives: //@ run-rustfix
- Attributes/features: #![allow(non_snake_case, dead_code)]
- Representative diagnostics: line 15: `//~^ ERROR lifetime may not live long enough` | line 22: `//~^ ERROR lifetime may not live long enough` | line 27: `//~^ ERROR lifetime may not live long enough` | line 32: `//~^ ERROR lifetime may not live long enough` | line 37: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 11: `// Test using `&self` sugar:` | line 15: `//~^ ERROR lifetime may not live long enough` | line 18: `// Test using `&Self` explicitly:` | line 22: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
