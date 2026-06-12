# Research: sources/rust/tests/ui/self/elision/lt-alias.rs

## Purpose
`lt-alias.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, type `Alias`, impl `Alias<'a>`, fn `take_self`, fn `take_Alias`, fn `take_Box_Alias`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `struct` `Struct` declared as `struct Struct<'a> { x: &'a u32 }`
- line 9: `type` `Alias` declared as `type Alias<'a> = Struct<'a>;`
- line 11: `impl` `Alias<'a>` declared as `impl<'a> Alias<'a> {`
- line 12: `fn` `take_self` declared as `fn take_self(self, f: &u32) -> &u32 {`
- line 16: `fn` `take_Alias` declared as `fn take_Alias(self: Alias<'a>, f: &u32) -> &u32 {`
- line 20: `fn` `take_Box_Alias` declared as `fn take_Box_Alias(self: Box<Alias<'a>>, f: &u32) -> &u32 {`
- line 24: `fn` `take_Box_Box_Alias` declared as `fn take_Box_Box_Alias(self: Box<Box<Alias<'a>>>, f: &u32) -> &u32 {`
- line 28: `fn` `take_Rc_Alias` declared as `fn take_Rc_Alias(self: Rc<Alias<'a>>, f: &u32) -> &u32 {`
- line 32: `fn` `take_Box_Rc_Alias` declared as `fn take_Box_Rc_Alias(self: Box<Rc<Alias<'a>>>, f: &u32) -> &u32 {`
- line 37: `fn` `main` declared as `fn main() { }`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/lt-alias.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 37 line(s); detected named item count: 10.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![allow(non_snake_case)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
