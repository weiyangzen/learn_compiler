# Research: sources/rust/tests/ui/self/arbitrary_self_types_struct_receiver_trait.rs

## Purpose
`arbitrary_self_types_struct_receiver_trait.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `SmartPtr`, impl `Receiver for SmartPtr<T>`, type `Target`, struct `Foo`, impl `Foo`, fn `x`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `struct` `SmartPtr` declared as `struct SmartPtr<T>(T);`
- line 8: `impl` `Receiver for SmartPtr<T>` declared as `impl<T> Receiver for SmartPtr<T> {`
- line 9: `type` `Target` declared as `type Target = T;`
- line 12: `struct` `Foo` declared as `struct Foo {`
- line 17: `impl` `Foo` declared as `impl Foo {`
- line 18: `fn` `x` declared as `fn x(self: &SmartPtr<Self>) -> i32 {`
- line 22: `fn` `y` declared as `fn y(self: SmartPtr<Self>) -> i32 {`
- line 27: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![feature(arbitrary_self_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 29: `assert_eq!(3, foo.x());`
- line 30: `assert_eq!(4, foo.y());`

## Dependencies
- line 4: `use std::ops::Receiver`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_struct_receiver_trait.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `Receiver`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 31 line(s); detected named item count: 8.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(arbitrary_self_types)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
