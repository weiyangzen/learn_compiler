# Research: sources/rust/tests/ui/self/elision/lt-self.rs

## Purpose
`lt-self.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, impl `Struct<'a>`, fn `take_self`, fn `take_Self`, fn `take_Box_Self`, fn `take_Box_Box_Self`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Struct` declared as `struct Struct<'a> {`
- line 12: `impl` `Struct<'a>` declared as `impl<'a> Struct<'a> {`
- line 13: `fn` `take_self` declared as `fn take_self(self, f: &u32) -> &u32 {`
- line 17: `fn` `take_Self` declared as `fn take_Self(self: Self, f: &u32) -> &u32 {`
- line 21: `fn` `take_Box_Self` declared as `fn take_Box_Self(self: Box<Self>, f: &u32) -> &u32 {`
- line 25: `fn` `take_Box_Box_Self` declared as `fn take_Box_Box_Self(self: Box<Box<Self>>, f: &u32) -> &u32 {`
- line 29: `fn` `take_Rc_Self` declared as `fn take_Rc_Self(self: Rc<Self>, f: &u32) -> &u32 {`
- line 33: `fn` `take_Box_Rc_Self` declared as `fn take_Box_Rc_Self(self: Box<Rc<Self>>, f: &u32) -> &u32 {`
- line 48: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 3: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::pin::Pin`
- line 6: `use std::rc::Rc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/lt-self.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 48 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![allow(non_snake_case)]
- Source comments that document intent: line 37: `// N/A` | line 38: `//fn take_Pin_Self(self: Pin<Self>, f: &u32) -> &u32 {` | line 39: `//    f` | line 42: `// N/A`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
