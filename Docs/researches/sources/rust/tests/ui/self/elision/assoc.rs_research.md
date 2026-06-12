# Research: sources/rust/tests/ui/self/elision/assoc.rs

## Purpose
`assoc.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Trait`, type `AssocType`, struct `Struct`, impl `Trait for Struct`, type `AssocType`, impl `Struct`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `trait` `Trait` declared as `trait Trait {`
- line 8: `type` `AssocType` declared as `type AssocType;`
- line 11: `struct` `Struct` declared as `struct Struct { }`
- line 13: `impl` `Trait for Struct` declared as `impl Trait for Struct {`
- line 14: `type` `AssocType` declared as `type AssocType = Self;`
- line 17: `impl` `Struct` declared as `impl Struct {`
- line 18: `fn` `assoc` declared as `fn assoc(self: <Struct as Trait>::AssocType, f: &u32) -> &u32 {`
- line 22: `fn` `box_AssocType` declared as `fn box_AssocType(self: Box<<Struct as Trait>::AssocType>, f: &u32) -> &u32 {`
- line 26: `fn` `rc_AssocType` declared as `fn rc_AssocType(self: Rc<<Struct as Trait>::AssocType>, f: &u32) -> &u32 {`
- line 30: `fn` `box_box_AssocType` declared as `fn box_box_AssocType(self: Box<Box<<Struct as Trait>::AssocType>>, f: &u32) -> &u32 {`
- line 34: `fn` `box_rc_AssocType` declared as `fn box_rc_AssocType(self: Box<Rc<<Struct as Trait>::AssocType>>, f: &u32) -> &u32 {`
- line 39: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 3: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::rc::Rc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/assoc.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 39 line(s); detected named item count: 12.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![allow(non_snake_case)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
