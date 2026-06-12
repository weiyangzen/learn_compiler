# Research: sources/rust/tests/ui/self/dispatch-dyn-incompatible-that-does-not-deref.rs

## Purpose
`dispatch-dyn-incompatible-that-does-not-deref.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `W`, trait `Foo`, fn `method`, fn `test`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 3 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `W` declared as `struct W;`
- line 7: `trait` `Foo` declared as `trait Foo: Deref<Target = W> {`
- line 8: `fn` `method` declared as `fn method(self: &W) {}`
- line 12: `fn` `test` declared as `fn test(x: &dyn Foo) {`
- line 18: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 14: `x.method();`

## Dependencies
- line 3: `use std::ops::Deref`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dispatch-dyn-incompatible-that-does-not-deref.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `dyn`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 18 line(s); detected named item count: 5.
- Inline diagnostic expectations: 3 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 9: `//~^ ERROR invalid `self` parameter type: `&W`` | line 13: `//~^ ERROR the trait `Foo` is not dyn compatible` | line 15: `//~^ ERROR the trait `Foo` is not dyn compatible`
- Source comments that document intent: line 1: `// Regression test for <https://github.com/rust-lang/rust/issues/141419>.` | line 9: `//~^ ERROR invalid `self` parameter type: `&W`` | line 13: `//~^ ERROR the trait `Foo` is not dyn compatible` | line 15: `//~^ ERROR the trait `Foo` is not dyn compatible`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
