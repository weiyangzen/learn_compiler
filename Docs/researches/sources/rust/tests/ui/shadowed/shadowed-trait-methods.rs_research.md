# Research: sources/rust/tests/ui/shadowed/shadowed-trait-methods.rs

## Purpose
`shadowed-trait-methods.rs` is a Rust compiler UI test for name shadowing and namespace resolution validation. Rust UI coverage for name shadowing, visibility, lifetime/type-parameter shadowing, pattern bindings, and primitive/type namespace ambiguity. Its visible test surface includes mod `foo`, trait `T`, impl `T for ()`, mod `bar`, fn `main`, struct `T`. It is driven by //@ edition:2015, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `mod` `foo` declared as `mod foo {`
- line 5: `trait` `T` declared as `pub trait T { fn f(&self) {} }`
- line 6: `impl` `T for ()` declared as `impl T for () {}`
- line 9: `mod` `bar` declared as `mod bar { pub use crate::foo::T; }`
- line 11: `fn` `main` declared as `fn main() {`
- line 13: `struct` `T` declared as `struct T;`

Directive and attribute surface:
- line 1: `//@ edition:2015`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 14: `().f() //~ ERROR no method`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/shadowed` and contributes to the `shadowed` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/shadowed/shadowed-trait-methods.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 15 line(s); detected named item count: 6.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ edition:2015
- Representative diagnostics: line 14: `//~ ERROR no method`
- Source comments that document intent: line 2: `// Test that methods from shadowed traits cannot be used`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
