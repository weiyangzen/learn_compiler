# Research: sources/rust/tests/ui/self/conflicting_inner.rs

## Purpose
`conflicting_inner.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Foo`, fn `foo`, struct `IndexVec`, impl `std::ops::Deref for IndexVec<T>`, type `Target`, fn `deref`. It is driven by //@ run-pass, //@ revisions: default feature, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `trait` `Foo` declared as `trait Foo {`
- line 10: `fn` `foo` declared as `fn foo(self) -> usize;`
- line 13: `struct` `IndexVec` declared as `struct IndexVec<T>(T);`
- line 15: `impl` `std::ops::Deref for IndexVec<T>` declared as `impl<T> std::ops::Deref for IndexVec<T> {`
- line 16: `type` `Target` declared as `type Target = T;`
- line 18: `fn` `deref` declared as `fn deref(&self) -> &Self::Target {`
- line 23: `impl` `Foo for &'a IndexVec<T>` declared as `impl<'a, T> Foo for &'a IndexVec<T> {`
- line 24: `fn` `foo` declared as `fn foo(self) -> usize {`
- line 29: `impl` `IndexVec<T>` declared as `impl<T> IndexVec<T> {`
- line 30: `fn` `foo` declared as `fn foo(self) -> usize {`
- line 35: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ revisions: default feature`
- line 3: `#![cfg_attr(feature, feature(arbitrary_self_types))]`
- line 8: `#[allow(dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 37: `assert_eq!(ivec.foo(), 1);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/conflicting_inner.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `Deref`.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 11.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ revisions: default feature
- Attributes/features: #![cfg_attr(feature, feature(arbitrary_self_types))]; #[allow(dead_code)]
- Source comments that document intent: line 5: `// This test aims to be like the IndexVec within rustc, and conflicts` | line 6: `// over its into_iter().`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
