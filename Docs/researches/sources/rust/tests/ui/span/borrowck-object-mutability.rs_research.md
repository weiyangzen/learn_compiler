# Research: sources/rust/tests/ui/span/borrowck-object-mutability.rs

## Purpose
`borrowck-object-mutability.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes trait `Foo`, fn `borrowed`, fn `borrowed_mut`, fn `borrowed_receiver`, fn `borrowed_mut_receiver`, fn `owned_receiver`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `trait` `Foo` declared as `trait Foo {`
- line 2: `fn` `borrowed` declared as `fn borrowed(&self);`
- line 3: `fn` `borrowed_mut` declared as `fn borrowed_mut(&mut self);`
- line 6: `fn` `borrowed_receiver` declared as `fn borrowed_receiver(x: &dyn Foo) {`
- line 11: `fn` `borrowed_mut_receiver` declared as `fn borrowed_mut_receiver(x: &mut dyn Foo) {`
- line 16: `fn` `owned_receiver` declared as `fn owned_receiver(x: Box<dyn Foo>) {`
- line 21: `fn` `mut_owned_receiver` declared as `fn mut_owned_receiver(mut x: Box<dyn Foo>) {`
- line 26: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 7: `x.borrowed();`
- line 8: `x.borrowed_mut(); //~ ERROR cannot borrow`
- line 12: `x.borrowed();`
- line 13: `x.borrowed_mut();`
- line 17: `x.borrowed();`
- line 18: `x.borrowed_mut(); //~ ERROR cannot borrow`
- line 22: `x.borrowed();`
- line 23: `x.borrowed_mut();`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/borrowck-object-mutability.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `dyn`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 26 line(s); detected named item count: 8.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 8: `//~ ERROR cannot borrow` | line 18: `//~ ERROR cannot borrow`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
