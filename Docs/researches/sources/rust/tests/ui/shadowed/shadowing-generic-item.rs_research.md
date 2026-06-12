# Research: sources/rust/tests/ui/shadowed/shadowing-generic-item.rs

## Purpose
`shadowing-generic-item.rs` is a Rust compiler UI test for name shadowing and namespace resolution validation. Rust UI coverage for name shadowing, visibility, lifetime/type-parameter shadowing, pattern bindings, and primitive/type namespace ambiguity. Its visible test surface includes struct `T`, fn `f`, mod `Foo`, fn `f`, fn `g`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `T` declared as `struct T { i: i32 }`
- line 4: `fn` `f` declared as `fn f<T>() {`
- line 8: `mod` `Foo` declared as `mod Foo {`
- line 9: `fn` `f` declared as `pub fn f() {}`
- line 11: `fn` `g` declared as `fn g<Foo>() {`
- line 15: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/shadowed/shadowing-generic-item.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 15 line(s); detected named item count: 6.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 5: `//~ ERROR expected struct, variant or union type, found type parameter `T`` | line 12: `//~ ERROR no associated function or constant named `f``
- Source comments that document intent: line 1: `//! Test that generic parameters shadow structs and modules with the same name.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
