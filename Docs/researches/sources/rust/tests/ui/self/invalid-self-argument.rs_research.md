# Research: sources/rust/tests/ui/self/invalid-self-argument.rs

## Purpose
`invalid-self-argument.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes fn `a`, fn `b`, struct `Foo`, impl `Foo`, fn `c`, fn `good`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `fn` `a` declared as `fn a(&self) {}`
- line 8: `fn` `b` declared as `fn b(foo: u32, &mut self) {}`
- line 12: `struct` `Foo` declared as `struct Foo {}`
- line 14: `impl` `Foo` declared as `impl Foo {`
- line 15: `fn` `c` declared as `fn c(foo: u32, self) {}`
- line 19: `fn` `good` declared as `fn good(&mut self, foo: u32) {}`
- line 22: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/invalid-self-argument.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 22 line(s); detected named item count: 7.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 4: `//~^ ERROR `self` parameter is only allowed in associated functions` | line 5: `//~| NOTE not semantically valid as function parameter` | line 6: `//~| NOTE associated functions are those in `impl` or `trait` definitions` | line 9: `//~^ ERROR unexpected `self` parameter in function` | line 10: `//~| NOTE must be the first parameter of an associated function`
- Source comments that document intent: line 1: `//! regression test for <https://github.com/rust-lang/rust/issues/55972>` | line 4: `//~^ ERROR `self` parameter is only allowed in associated functions` | line 5: `//~| NOTE not semantically valid as function parameter` | line 6: `//~| NOTE associated functions are those in `impl` or `trait` definitions`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
