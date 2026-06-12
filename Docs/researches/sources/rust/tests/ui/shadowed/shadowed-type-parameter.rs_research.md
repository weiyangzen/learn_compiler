# Research: sources/rust/tests/ui/shadowed/shadowed-type-parameter.rs

## Purpose
`shadowed-type-parameter.rs` is a Rust compiler UI test for name shadowing and namespace resolution validation. Rust UI coverage for name shadowing, visibility, lifetime/type-parameter shadowing, pattern bindings, and primitive/type namespace ambiguity. Its visible test surface includes struct `Foo`, impl `Foo<T>`, fn `shadow_in_method`, fn `not_shadow_in_item`, struct `Bar`, fn `foo`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 3 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `Foo` declared as `struct Foo<T>(T);`
- line 7: `impl` `Foo<T>` declared as `impl<T> Foo<T> {`
- line 8: `fn` `shadow_in_method` declared as `fn shadow_in_method<T>(&self) {}`
- line 11: `fn` `not_shadow_in_item` declared as `fn not_shadow_in_item<U>(&self) {`
- line 12: `struct` `Bar` declared as `struct Bar<T, U>(T,U); // not a shadow, separate item`
- line 13: `fn` `foo` declared as `fn foo<T, U>() {} // same`
- line 17: `trait` `Bar` declared as `trait Bar<T> {`
- line 18: `fn` `dummy` declared as `fn dummy(&self) -> T;`
- line 20: `fn` `shadow_in_required` declared as `fn shadow_in_required<T>(&self);`
- line 23: `fn` `shadow_in_provided` declared as `fn shadow_in_provided<T>(&self) {}`
- line 26: `fn` `not_shadow_in_required` declared as `fn not_shadow_in_required<U>(&self);`
- line 27: `fn` `not_shadow_in_provided` declared as `fn not_shadow_in_provided<U>(&self) {}`
- line 30: `fn` `main` declared as `fn main() {}`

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
- The file lives in `sources/rust/tests/ui/shadowed` and contributes to the `shadowed` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/shadowed/shadowed-type-parameter.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 30 line(s); detected named item count: 13.
- Inline diagnostic expectations: 3 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 9: `//~^ ERROR the name `T` is already used` | line 21: `//~^ ERROR the name `T` is already used` | line 24: `//~^ ERROR the name `T` is already used`
- Source comments that document intent: line 1: `// Test that shadowed lifetimes generate an error.` | line 9: `//~^ ERROR the name `T` is already used` | line 21: `//~^ ERROR the name `T` is already used` | line 24: `//~^ ERROR the name `T` is already used`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
