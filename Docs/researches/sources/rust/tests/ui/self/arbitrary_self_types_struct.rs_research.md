# Research: sources/rust/tests/ui/self/arbitrary_self_types_struct.rs

## Purpose
`arbitrary_self_types_struct.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Foo`, impl `Foo`, fn `x`, fn `y`, fn `main`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `Foo` declared as `struct Foo {`
- line 10: `impl` `Foo` declared as `impl Foo {`
- line 11: `fn` `x` declared as `fn x(self: &Rc<Self>) -> i32 {`
- line 15: `fn` `y` declared as `fn y(self: Rc<Self>) -> i32 {`
- line 20: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 22: `assert_eq!(3, foo.x());`
- line 23: `assert_eq!(4, foo.y());`

## Dependencies
- line 3: `use std::rc::Rc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_struct.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 24 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
