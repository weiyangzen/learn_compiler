# Research: sources/rust/tests/ui/self/elision/ref-mut-struct-async.rs

## Purpose
`ref-mut-struct-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, impl `Struct`, fn `ref_Struct`, fn `box_ref_Struct`, fn `pin_ref_Struct`, fn `box_box_ref_Struct`. It is driven by //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 5 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `struct` `Struct` declared as `struct Struct { }`
- line 9: `impl` `Struct` declared as `impl Struct {`
- line 12: `fn` `ref_Struct` declared as `async fn ref_Struct(self: &mut Struct, f: &u32) -> &u32 {`
- line 17: `fn` `box_ref_Struct` declared as `async fn box_ref_Struct(self: Box<&mut Struct>, f: &u32) -> &u32 {`
- line 22: `fn` `pin_ref_Struct` declared as `async fn pin_ref_Struct(self: Pin<&mut Struct>, f: &u32) -> &u32 {`
- line 27: `fn` `box_box_ref_Struct` declared as `async fn box_box_ref_Struct(self: Box<Box<&mut Struct>>, f: &u32) -> &u32 {`
- line 32: `fn` `box_pin_ref_Struct` declared as `async fn box_pin_ref_Struct(self: Box<Pin<&mut Struct>>, f: &u32) -> &u32 {`
- line 38: `fn` `main` declared as `fn main() { }`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-mut-struct-async.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`, `async`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 8.
- Inline diagnostic expectations: 5 marker(s).
- Compiletest directives: //@ edition:2018
- Attributes/features: #![allow(non_snake_case)]
- Representative diagnostics: line 14: `//~^ ERROR lifetime may not live long enough` | line 19: `//~^ ERROR lifetime may not live long enough` | line 24: `//~^ ERROR lifetime may not live long enough` | line 29: `//~^ ERROR lifetime may not live long enough` | line 34: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 10: `// Test using `&mut Struct` explicitly:` | line 14: `//~^ ERROR lifetime may not live long enough` | line 19: `//~^ ERROR lifetime may not live long enough` | line 24: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
