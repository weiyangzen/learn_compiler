# Research: sources/rust/tests/ui/sized/coinductive-2.rs

## Purpose
`coinductive-2.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes struct `Node`, trait `CollectionFactory`, type `Collection`, impl `CollectionFactory<T> for Vec<()>`, type `Collection`, trait `Collection`. It is driven by //@ run-pass, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 2: `struct` `Node` declared as `struct Node<C: CollectionFactory<Self>> {`
- line 6: `trait` `CollectionFactory` declared as `trait CollectionFactory<T> {`
- line 7: `type` `Collection` declared as `type Collection;`
- line 10: `impl` `CollectionFactory<T> for Vec<()>` declared as `impl<T> CollectionFactory<T> for Vec<()> {`
- line 11: `type` `Collection` declared as `type Collection = Vec<T>;`
- line 14: `trait` `Collection` declared as `trait Collection<T>: Sized { //~ WARN trait `Collection` is never used`
- line 15: `fn` `push` declared as `fn push(&mut self, v: T);`
- line 18: `impl` `Collection<T> for Vec<T>` declared as `impl<T> Collection<T> for Vec<T> {`
- line 19: `fn` `push` declared as `fn push(&mut self, v: T) {`
- line 24: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 20: `self.push(v)`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized` and contributes to the `sized` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/coinductive-2.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `Sized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 28 line(s); detected named item count: 10.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ run-pass
- Representative diagnostics: line 14: `//~ WARN trait `Collection` is never used`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
