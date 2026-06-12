# Research: sources/rust/tests/ui/self/ufcs-explicit-self.rs

## Purpose
`ufcs-explicit-self.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Foo`, impl `Foo`, fn `foo`, fn `bar`, fn `baz`, struct `Bar`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `Foo` declared as `struct Foo {`
- line 9: `impl` `Foo` declared as `impl Foo {`
- line 10: `fn` `foo` declared as `fn foo(self: Foo, x: isize) -> isize {`
- line 13: `fn` `bar` declared as `fn bar(self: &Foo, x: isize) -> isize {`
- line 16: `fn` `baz` declared as `fn baz(self: Box<Foo>, x: isize) -> isize {`
- line 22: `struct` `Bar` declared as `struct Bar<T> {`
- line 26: `impl` `Bar<T>` declared as `impl<T> Bar<T> {`
- line 27: `fn` `foo` declared as `fn foo(self: Bar<T>, x: isize) -> isize {`
- line 30: `fn` `bar` declared as `fn bar<'a>(self: &'a Bar<T>, x: isize) -> isize {`
- line 33: `fn` `baz` declared as `fn baz(self: Bar<T>, x: isize) -> isize {`
- line 38: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(dead_code)]`
- line 4: `#[derive(Copy, Clone)]`
- line 21: `#[derive(Copy, Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 42: `println!("{} {} {}", foo.foo(2), foo.bar(2), foo.baz(2));`
- line 46: `println!("{} {} {}", bar.foo(2), bar.bar(2), bar.baz(2));`
- line 48: `println!("{} {} {}", bar.foo(2), bar.bar(2), bar.baz(2));`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/ufcs-explicit-self.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 49 line(s); detected named item count: 11.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(dead_code)]; #[derive(Copy, Clone)]; #[derive(Copy, Clone)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
