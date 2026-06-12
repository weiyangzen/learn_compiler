# Research: sources/rust/tests/ui/span/borrowck-call-method-from-mut-aliasable.rs

## Purpose
`borrowck-call-method-from-mut-aliasable.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes struct `Foo`, impl `Foo`, fn `f`, fn `h`, fn `a`, fn `b`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `struct` `Foo` declared as `struct Foo {`
- line 5: `impl` `Foo` declared as `impl Foo {`
- line 6: `fn` `f` declared as `pub fn f(&self) {}`
- line 7: `fn` `h` declared as `pub fn h(&mut self) {}`
- line 10: `fn` `a` declared as `fn a(x: &mut Foo) {`
- line 15: `fn` `b` declared as `fn b(x: &Foo) {`
- line 20: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 11: `x.f();`
- line 12: `x.h();`
- line 16: `x.f();`
- line 17: `x.h(); //~ ERROR cannot borrow`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/borrowck-call-method-from-mut-aliasable.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 21 line(s); detected named item count: 7.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 17: `//~ ERROR cannot borrow`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
