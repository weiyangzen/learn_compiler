# Research: sources/rust/tests/ui/single-use-lifetime/one-use-in-trait-method-argument.rs

## Purpose
`one-use-in-trait-method-argument.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes struct `Foo`, impl `Iterator for Foo<'f>`, type `Item`, fn `next`, trait `Bar`, fn `bar`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Foo` declared as `struct Foo<'f> {`
- line 12: `impl` `Iterator for Foo<'f>` declared as `impl<'f> Iterator for Foo<'f> {`
- line 13: `type` `Item` declared as `type Item = &'f u32;`
- line 15: `fn` `next` declared as `fn next<'g>(&'g mut self) -> Option<Self::Item> { //~ ERROR `'g` only used once`
- line 21: `trait` `Bar` declared as `trait Bar<'a> {`
- line 23: `fn` `bar` declared as `fn bar(x: Foo<'a>);`
- line 26: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 4: `#![deny(single_use_lifetimes)]`
- line 5: `#![allow(dead_code)]`
- line 6: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/one-use-in-trait-method-argument.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 26 line(s); detected named item count: 7.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![deny(single_use_lifetimes)]; #![allow(dead_code)]; #![allow(unused_variables)]
- Representative diagnostics: line 15: `//~ ERROR `'g` only used once` | line 16: `//~^ HELP elide the single-use lifetime`
- Source comments that document intent: line 1: `// Test that we DO warn for a lifetime on an impl used only in `&self`` | line 2: `// in a trait method.` | line 16: `//~^ HELP elide the single-use lifetime` | line 22: `// But we should not warn here.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
