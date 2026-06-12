# Research: sources/rust/tests/ui/single-use-lifetime/one-use-in-struct.rs

## Purpose
`one-use-in-struct.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes struct `Foo`, enum `Bar`, trait `Baz`, struct `Quux`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `struct` `Foo` declared as `struct Foo<'f> {`
- line 16: `enum` `Bar` declared as `enum Bar<'f> {`
- line 20: `trait` `Baz` declared as `trait Baz<'f> {}`
- line 24: `struct` `Quux` declared as `struct Quux<'a> {`
- line 28: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 5: `//@ check-pass`
- line 8: `#![forbid(single_use_lifetimes)]`
- line 9: `#![allow(dead_code)]`
- line 10: `#![allow(unused_variables)]`
- line 23: `#[derive(Debug)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/one-use-in-struct.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.

## Test and Build Signals
- Source size: 28 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![forbid(single_use_lifetimes)]; #![allow(dead_code)]; #![allow(unused_variables)]; #[derive(Debug)]
- Source comments that document intent: line 1: `// Test that we do not warn for named lifetimes in structs,` | line 2: `// even when they are only used once (since to not use a named` | line 3: `// lifetime is illegal!)` | line 7: `// Use forbid to verify that `automatically_derived` is handled correctly.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
