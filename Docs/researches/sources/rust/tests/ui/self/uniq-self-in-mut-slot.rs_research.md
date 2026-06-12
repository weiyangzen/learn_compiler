# Research: sources/rust/tests/ui/self/uniq-self-in-mut-slot.rs

## Purpose
`uniq-self-in-mut-slot.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `X`, trait `Changer`, fn `change`, impl `Changer for X`, fn `change`, fn `main`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `X` declared as `struct X {`
- line 7: `trait` `Changer` declared as `trait Changer {`
- line 8: `fn` `change` declared as `fn change(self: Box<Self>) -> Box<Self>;`
- line 11: `impl` `Changer for X` declared as `impl Changer for X {`
- line 12: `fn` `change` declared as `fn change(mut self: Box<X>) -> Box<X> {`
- line 18: `fn` `main` declared as `pub fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 20: `let new_x = x.change();`
- line 21: `assert_eq!(new_x.a, 55);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/uniq-self-in-mut-slot.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 22 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
