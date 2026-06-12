# Research: sources/rust/tests/ui/span/import-ty-params.rs

## Purpose
`import-ty-params.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes mod `a`, mod `b`, mod `c`, struct `S`, macro_rules `import`, fn `f1`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 3 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `mod` `a` declared as `mod a {`
- line 2: `mod` `b` declared as `pub mod b {`
- line 3: `mod` `c` declared as `pub mod c {`
- line 4: `struct` `S` declared as `pub struct S<T>(T);`
- line 9: `macro_rules` `import` declared as `macro_rules! import {`
- line 13: `fn` `f1` declared as `fn f1() {`
- line 16: `fn` `f2` declared as `fn f2() {`
- line 19: `fn` `f3` declared as `fn f3() {`
- line 23: `fn` `main` declared as `fn main() {}`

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
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/import-ty-params.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 23 line(s); detected named item count: 9.
- Inline diagnostic expectations: 3 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 14: `//~ ERROR unexpected generic arguments in path` | line 17: `//~ ERROR unexpected generic arguments in path` | line 20: `//~ ERROR unexpected generic arguments in path`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
