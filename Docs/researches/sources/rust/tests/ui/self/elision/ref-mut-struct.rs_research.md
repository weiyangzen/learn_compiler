# Research: sources/rust/tests/ui/self/elision/ref-mut-struct.rs

## Purpose
`ref-mut-struct.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, impl `Struct`, fn `ref_Struct`, fn `box_ref_Struct`, fn `pin_ref_Struct`, fn `box_box_ref_Struct`. It is driven by //@ run-rustfix, and its inline markers indicate a compile-fail or diagnostic-shape signal with 5 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `struct` `Struct` declared as `struct Struct {}`
- line 8: `impl` `Struct` declared as `impl Struct {`
- line 11: `fn` `ref_Struct` declared as `fn ref_Struct(self: &mut Struct, f: &u32) -> &u32 {`
- line 16: `fn` `box_ref_Struct` declared as `fn box_ref_Struct(self: Box<&mut Struct>, f: &u32) -> &u32 {`
- line 21: `fn` `pin_ref_Struct` declared as `fn pin_ref_Struct(self: Pin<&mut Struct>, f: &u32) -> &u32 {`
- line 26: `fn` `box_box_ref_Struct` declared as `fn box_box_ref_Struct(self: Box<Box<&mut Struct>>, f: &u32) -> &u32 {`
- line 31: `fn` `box_pin_ref_Struct` declared as `fn box_pin_ref_Struct(self: Box<Pin<&mut Struct>>, f: &u32) -> &u32 {`
- line 37: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-mut-struct.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 37 line(s); detected named item count: 8.
- Inline diagnostic expectations: 5 marker(s).
- Compiletest directives: //@ run-rustfix
- Attributes/features: #![allow(non_snake_case, dead_code)]
- Representative diagnostics: line 13: `//~^ ERROR lifetime may not live long enough` | line 18: `//~^ ERROR lifetime may not live long enough` | line 23: `//~^ ERROR lifetime may not live long enough` | line 28: `//~^ ERROR lifetime may not live long enough` | line 33: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 9: `// Test using `&mut Struct` explicitly:` | line 13: `//~^ ERROR lifetime may not live long enough` | line 18: `//~^ ERROR lifetime may not live long enough` | line 23: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
