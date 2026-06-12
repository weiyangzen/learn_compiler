# Research: sources/rust/tests/ui/sized/recursive-type-infinite-size.rs

## Purpose
`recursive-type-infinite-size.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes struct `Baz`, struct `Foo`, impl `Foo`, fn `bar`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `Baz` declared as `struct Baz {`
- line 8: `struct` `Foo` declared as `struct Foo {`
- line 12: `impl` `Foo` declared as `impl Foo {`
- line 13: `fn` `bar` declared as `fn bar(&self) {}`
- line 16: `fn` `main` declared as `fn main() {}`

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
- The file lives in `sources/rust/tests/ui/sized` and contributes to the `sized` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/recursive-type-infinite-size.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 5.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 5: `//~^ ERROR recursive types `Baz` and `Foo` have infinite size`
- Source comments that document intent: line 1: `//! Check for compilation errors when recursive types are defined in a way` | line 2: `//! that leads to an infinite size.` | line 5: `//~^ ERROR recursive types `Baz` and `Foo` have infinite size`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
