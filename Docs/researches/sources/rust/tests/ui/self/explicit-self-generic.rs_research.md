# Research: sources/rust/tests/ui/self/explicit-self-generic.rs

## Purpose
`explicit-self-generic.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `LM`, enum `HashMap`, fn `linear_map`, impl `HashMap<K,V>`, fn `len`, fn `main`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `LM` declared as `struct LM { resize_at: usize, size: usize }`
- line 7: `enum` `HashMap` declared as `enum HashMap<K,V> {`
- line 11: `fn` `linear_map` declared as `fn linear_map<K,V>() -> HashMap<K,V> {`
- line 17: `impl` `HashMap<K,V>` declared as `impl<K,V> HashMap<K,V> {`
- line 18: `fn` `len` declared as `pub fn len(&mut self) -> usize {`
- line 25: `fn` `main` declared as `pub fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(dead_code)]`
- line 4: `#[derive(Copy, Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 27: `assert_eq!(m.len(), 0);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/explicit-self-generic.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 28 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(dead_code)]; #[derive(Copy, Clone)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
