# Research: sources/rust/tests/ui/self/elision/nested-item.rs

## Purpose
`nested-item.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes fn `wrap`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `fn` `wrap` declared as `fn wrap(self: Wrap<{ fn bar(&self) {} }>) -> &() {`
- line 13: `fn` `main` declared as `fn main() {}`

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
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/nested-item.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 13 line(s); detected named item count: 2.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 6: `//~^ ERROR `self` parameter is only allowed in associated functions` | line 7: `//~| ERROR `self` parameter is only allowed in associated functions` | line 8: `//~| ERROR missing lifetime specifier` | line 9: `//~| ERROR cannot find type `Wrap` in this scope`
- Source comments that document intent: line 1: `// Regression test for #110899.` | line 2: `// When looking for the elided lifetime for `wrap`,` | line 3: `// we must not consider the lifetimes in `bar` as candidates.` | line 6: `//~^ ERROR `self` parameter is only allowed in associated functions`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
