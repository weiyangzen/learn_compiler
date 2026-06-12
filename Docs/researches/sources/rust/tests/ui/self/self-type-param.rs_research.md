# Research: sources/rust/tests/ui/self/self-type-param.rs

## Purpose
`self-type-param.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `MyTrait`, fn `f`, struct `S`, impl `MyTrait for S`, fn `f`, fn `main`. It is driven by //@ build-pass (FIXME(62277): could be check-pass?), and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `trait` `MyTrait` declared as `trait MyTrait {`
- line 5: `fn` `f` declared as `fn f(&self) -> Self;`
- line 8: `struct` `S` declared as `struct S {`
- line 12: `impl` `MyTrait for S` declared as `impl MyTrait for S {`
- line 13: `fn` `f` declared as `fn f(&self) -> S {`
- line 18: `fn` `main` declared as `pub fn main() {}`

Directive and attribute surface:
- line 1: `//@ build-pass (FIXME(62277): could be check-pass?)`
- line 2: `#![allow(dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/self-type-param.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 18 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ build-pass (FIXME(62277): could be check-pass?)
- Attributes/features: #![allow(dead_code)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
