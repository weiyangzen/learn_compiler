# Research: sources/rust/tests/ui/self/elision/ref-assoc-async.rs

## Purpose
`ref-assoc-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Trait`, type `AssocType`, struct `Struct`, impl `Trait for Struct`, type `AssocType`, impl `Struct`. It is driven by //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 5 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `trait` `Trait` declared as `trait Trait {`
- line 8: `type` `AssocType` declared as `type AssocType;`
- line 11: `struct` `Struct` declared as `struct Struct { }`
- line 13: `impl` `Trait for Struct` declared as `impl Trait for Struct {`
- line 14: `type` `AssocType` declared as `type AssocType = Self;`
- line 17: `impl` `Struct` declared as `impl Struct {`
- line 18: `fn` `ref_AssocType` declared as `async fn ref_AssocType(self: &<Struct as Trait>::AssocType, f: &u32) -> &u32 {`
- line 23: `fn` `box_ref_AssocType` declared as `async fn box_ref_AssocType(self: Box<&<Struct as Trait>::AssocType>, f: &u32) -> &u32 {`
- line 28: `fn` `pin_ref_AssocType` declared as `async fn pin_ref_AssocType(self: Pin<&<Struct as Trait>::AssocType>, f: &u32) -> &u32 {`
- line 33: `fn` `box_box_ref_AssocType` declared as `async fn box_box_ref_AssocType(self: Box<Box<&<Struct as Trait>::AssocType>>, f: &u32) -> &u32 {`
- line 38: `fn` `box_pin_ref_AssocType` declared as `async fn box_pin_ref_AssocType(self: Box<Pin<&<Struct as Trait>::AssocType>>, f: &u32) -> &u32 {`
- line 44: `fn` `main` declared as `fn main() { }`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-assoc-async.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `lifetime`, `async`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 44 line(s); detected named item count: 12.
- Inline diagnostic expectations: 5 marker(s).
- Compiletest directives: //@ edition:2018
- Attributes/features: #![allow(non_snake_case)]
- Representative diagnostics: line 20: `//~^ ERROR lifetime may not live long enough` | line 25: `//~^ ERROR lifetime may not live long enough` | line 30: `//~^ ERROR lifetime may not live long enough` | line 35: `//~^ ERROR lifetime may not live long enough` | line 40: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 20: `//~^ ERROR lifetime may not live long enough` | line 25: `//~^ ERROR lifetime may not live long enough` | line 30: `//~^ ERROR lifetime may not live long enough` | line 35: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
