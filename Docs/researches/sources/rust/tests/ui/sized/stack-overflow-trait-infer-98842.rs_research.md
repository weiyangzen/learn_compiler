# Research: sources/rust/tests/ui/sized/stack-overflow-trait-infer-98842.rs

## Purpose
`stack-overflow-trait-infer-98842.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes struct `Foo`, const `_`, fn `main`. It is driven by //@ check-fail, //@ edition:2021, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Foo` declared as `struct Foo(<&'static Foo as ::core::ops::Deref>::Target);`
- line 13: `const` `_` declared as `const _: *const Foo = 0 as _;`
- line 15: `fn` `main` declared as `pub fn main() {}`

Directive and attribute surface:
- line 3: `//@ check-fail`
- line 4: `//@ edition:2021`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized` and contributes to the `sized` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/stack-overflow-trait-infer-98842.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 15 line(s); detected named item count: 3.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ check-fail; //@ edition:2021
- Representative diagnostics: line 9: `//~^ ERROR cycle detected when computing layout of `Foo``
- Source comments that document intent: line 1: `// #98842 stack overflow in trait inference` | line 2: `// issue: rust-lang/rust#98842` | line 6: `// If the inner `Foo` is named through an associated type,` | line 7: `// the "infinite size" error does not occur.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
