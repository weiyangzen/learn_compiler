# Research: sources/rust/tests/ui/single-use-lifetime/two-uses-in-inherent-impl-header.rs

## Purpose
`two-uses-in-inherent-impl-header.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes struct `Foo`, impl `Foo<'f>`, fn `inherent_a`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `struct` `Foo` declared as `struct Foo<'f> {`
- line 13: `impl` `Foo<'f>` declared as `impl<'f> Foo<'f> {`
- line 14: `fn` `inherent_a` declared as `fn inherent_a(&self, data: &'f u32) {}`
- line 17: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 3: `//@ check-pass`
- line 5: `#![deny(single_use_lifetimes)]`
- line 6: `#![allow(dead_code)]`
- line 7: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/two-uses-in-inherent-impl-header.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.

## Test and Build Signals
- Source size: 17 line(s); detected named item count: 4.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![deny(single_use_lifetimes)]; #![allow(dead_code)]; #![allow(unused_variables)]
- Source comments that document intent: line 1: `// Test that we DO NOT warn for a lifetime used twice in an impl.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
