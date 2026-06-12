# Research: sources/rust/tests/ui/self/suggest-self-2.rs

## Purpose
`suggest-self-2.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Foo`, impl `Foo`, fn `foo`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 8 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `struct` `Foo` declared as `struct Foo {}`
- line 3: `impl` `Foo` declared as `impl Foo {`
- line 4: `fn` `foo` declared as `fn foo(&self) {`
- line 25: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 20: `self.bar();`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/suggest-self-2.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 25 line(s); detected named item count: 4.
- Inline diagnostic expectations: 8 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 6: `//~^ ERROR cannot find function `bar` in this scope` | line 7: `//~| HELP try calling `bar` as a method` | line 10: `//~^ ERROR cannot find function `bar` in this scope` | line 11: `//~| HELP try calling `bar` as a method` | line 14: `//~^ ERROR cannot find function `bar` in this scope`
- Source comments that document intent: line 6: `//~^ ERROR cannot find function `bar` in this scope` | line 7: `//~| HELP try calling `bar` as a method` | line 10: `//~^ ERROR cannot find function `bar` in this scope` | line 11: `//~| HELP try calling `bar` as a method`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
