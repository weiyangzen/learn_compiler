# Research: sources/rust/tests/ui/shadowed/shadowed-use-visibility.rs

## Purpose
`shadowed-use-visibility.rs` is a Rust compiler UI test for name shadowing and namespace resolution validation. Rust UI coverage for name shadowing, visibility, lifetime/type-parameter shadowing, pattern bindings, and primitive/type namespace ambiguity. Its visible test surface includes mod `foo`, fn `f`, mod `bar`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `mod` `foo` declared as `mod foo {`
- line 2: `fn` `f` declared as `pub fn f() {}`
- line 8: `mod` `bar` declared as `mod bar {`
- line 16: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `use crate::foo as bar`
- line 9: `use crate::foo::bar::f as g; //~ ERROR module import `bar` is private`
- line 11: `use crate::foo as f`
- line 15: `use bar::f::f; //~ ERROR module import `f` is private`
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/shadowed` and contributes to the `shadowed` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/shadowed/shadowed-use-visibility.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 4.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 9: `//~ ERROR module import `bar` is private` | line 15: `//~ ERROR module import `f` is private`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
