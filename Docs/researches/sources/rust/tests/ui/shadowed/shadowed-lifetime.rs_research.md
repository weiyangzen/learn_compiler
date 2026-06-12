# Research: sources/rust/tests/ui/shadowed/shadowed-lifetime.rs

## Purpose
`shadowed-lifetime.rs` is a Rust compiler UI test for name shadowing and namespace resolution validation. Rust UI coverage for name shadowing, visibility, lifetime/type-parameter shadowing, pattern bindings, and primitive/type namespace ambiguity. Its visible test surface includes struct `Foo`, impl `Foo<'a>`, fn `shadow_in_method`, fn `shadow_in_type`, fn `not_shadow_in_item`, struct `Bar`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `Foo` declared as `struct Foo<'a>(&'a isize);`
- line 5: `impl` `Foo<'a>` declared as `impl<'a> Foo<'a> {`
- line 6: `fn` `shadow_in_method` declared as `fn shadow_in_method<'a>(&'a self) -> &'a isize {`
- line 11: `fn` `shadow_in_type` declared as `fn shadow_in_type<'b>(&'b self) -> &'b isize {`
- line 17: `fn` `not_shadow_in_item` declared as `fn not_shadow_in_item<'b>(&'b self) {`
- line 18: `struct` `Bar` declared as `struct Bar<'a, 'b>(&'a isize, &'b isize); // not a shadow, separate item`
- line 19: `fn` `foo` declared as `fn foo<'a, 'b>(x: &'a isize, y: &'b isize) { } // same`
- line 23: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 12: `let x: for<'b> fn(&'b isize) = panic!();`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/shadowed` and contributes to the `shadowed` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/shadowed/shadowed-lifetime.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 24 line(s); detected named item count: 8.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 7: `//~^ ERROR lifetime name `'a` shadows a lifetime name that is already in scope` | line 13: `//~^ ERROR lifetime name `'b` shadows a lifetime name that is already in scope`
- Source comments that document intent: line 1: `// Test that shadowed lifetimes generate an error.` | line 7: `//~^ ERROR lifetime name `'a` shadows a lifetime name that is already in scope` | line 13: `//~^ ERROR lifetime name `'b` shadows a lifetime name that is already in scope`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
