# Research: sources/rust/tests/ui/self/elision/lt-assoc-async.rs

## Purpose
`lt-assoc-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Trait`, type `AssocType`, struct `Struct`, impl `Trait for Struct<'a>`, type `AssocType`, impl `Struct<'a>`. It is driven by //@ check-pass, //@ edition:2018, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `trait` `Trait` declared as `trait Trait {`
- line 9: `type` `AssocType` declared as `type AssocType;`
- line 12: `struct` `Struct` declared as `struct Struct<'a> { x: &'a u32 }`
- line 14: `impl` `Trait for Struct<'a>` declared as `impl<'a> Trait for Struct<'a> {`
- line 15: `type` `AssocType` declared as `type AssocType = Self;`
- line 18: `impl` `Struct<'a>` declared as `impl<'a> Struct<'a> {`
- line 19: `fn` `take_self` declared as `async fn take_self(self, f: &u32) -> &u32 {`
- line 23: `fn` `take_AssocType` declared as `async fn take_AssocType(self: <Struct<'a> as Trait>::AssocType, f: &u32) -> &u32 {`
- line 27: `fn` `take_Box_AssocType` declared as `async fn take_Box_AssocType(self: Box<<Struct<'a> as Trait>::AssocType>, f: &u32) -> &u32 {`
- line 31: `fn` `take_Box_Box_AssocType` declared as `async fn take_Box_Box_AssocType(`
- line 38: `fn` `take_Rc_AssocType` declared as `async fn take_Rc_AssocType(self: Rc<<Struct<'a> as Trait>::AssocType>, f: &u32) -> &u32 {`
- line 42: `fn` `take_Box_Rc_AssocType` declared as `async fn take_Box_Rc_AssocType(`
- line 50: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `//@ edition:2018`
- line 4: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::rc::Rc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/lt-assoc-async.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `async`.

## Test and Build Signals
- Source size: 50 line(s); detected named item count: 13.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ edition:2018
- Attributes/features: #![allow(non_snake_case)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
