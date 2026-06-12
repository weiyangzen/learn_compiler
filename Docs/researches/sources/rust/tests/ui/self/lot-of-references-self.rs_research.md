# Research: sources/rust/tests/ui/self/lot-of-references-self.rs

## Purpose
`lot-of-references-self.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `A`, impl `A`, fn `a`, fn `b`, fn `c`, fn `d`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 14 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `struct` `A` declared as `struct A ;`
- line 3: `impl` `A` declared as `impl A {`
- line 4: `fn` `a` declared as `fn a(&&self) {}`
- line 7: `fn` `b` declared as `fn b(&&&&&&self) {}`
- line 10: `fn` `c` declared as `fn c(&self) {}`
- line 11: `fn` `d` declared as `fn d(&mut &self) {}`
- line 14: `fn` `e` declared as `fn e(&mut &&&self) {}`
- line 17: `fn` `f` declared as `fn f(&mut &mut &mut self) {}`
- line 20: `fn` `g` declared as `fn g(&mut & &mut self) {}`
- line 23: `fn` `h` declared as `fn h(&mut & & & && & & self) {}`
- line 28: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/lot-of-references-self.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 28 line(s); detected named item count: 11.
- Inline diagnostic expectations: 14 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 5: `//~^ ERROR expected one of` | line 6: `//~| HELP `self` should be `self`, `&self` or `&mut self`, consider removing extra references` | line 8: `//~^ ERROR expected one of` | line 9: `//~| HELP `self` should be `self`, `&self` or `&mut self`, consider removing extra references` | line 12: `//~^ ERROR expected one of`
- Source comments that document intent: line 5: `//~^ ERROR expected one of` | line 6: `//~| HELP `self` should be `self`, `&self` or `&mut self`, consider removing extra references` | line 8: `//~^ ERROR expected one of` | line 9: `//~| HELP `self` should be `self`, `&self` or `&mut self`, consider removing extra references`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
