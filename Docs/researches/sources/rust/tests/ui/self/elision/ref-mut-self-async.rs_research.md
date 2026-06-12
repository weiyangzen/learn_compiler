# Research: sources/rust/tests/ui/self/elision/ref-mut-self-async.rs

## Purpose
`ref-mut-self-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, impl `Struct`, fn `ref_self`, fn `ref_Self`, fn `box_ref_Self`, fn `pin_ref_Self`. It is driven by //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 6 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `struct` `Struct` declared as `struct Struct { }`
- line 9: `impl` `Struct` declared as `impl Struct {`
- line 12: `fn` `ref_self` declared as `async fn ref_self(&mut self, f: &u32) -> &u32 {`
- line 19: `fn` `ref_Self` declared as `async fn ref_Self(self: &mut Self, f: &u32) -> &u32 {`
- line 24: `fn` `box_ref_Self` declared as `async fn box_ref_Self(self: Box<&mut Self>, f: &u32) -> &u32 {`
- line 29: `fn` `pin_ref_Self` declared as `async fn pin_ref_Self(self: Pin<&mut Self>, f: &u32) -> &u32 {`
- line 34: `fn` `box_box_ref_Self` declared as `async fn box_box_ref_Self(self: Box<Box<&mut Self>>, f: &u32) -> &u32 {`
- line 39: `fn` `box_pin_ref_Self` declared as `async fn box_pin_ref_Self(self: Box<Pin<&mut Self>>, f: &u32) -> &u32 {`
- line 45: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ edition:2018`
- line 3: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-mut-self-async.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `lifetime`, `async`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 45 line(s); detected named item count: 9.
- Inline diagnostic expectations: 6 marker(s).
- Compiletest directives: //@ edition:2018
- Attributes/features: #![allow(non_snake_case)]
- Representative diagnostics: line 14: `//~^ ERROR lifetime may not live long enough` | line 21: `//~^ ERROR lifetime may not live long enough` | line 26: `//~^ ERROR lifetime may not live long enough` | line 31: `//~^ ERROR lifetime may not live long enough` | line 36: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 10: `// Test using `&mut self` sugar:` | line 14: `//~^ ERROR lifetime may not live long enough` | line 17: `// Test using `&mut Self` explicitly:` | line 21: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
