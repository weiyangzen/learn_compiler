# Research: sources/rust/tests/ui/single-use-lifetime/fn-types.rs

## Purpose
`fn-types.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes struct `Foo`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Foo` declared as `struct Foo {`
- line 16: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `#![deny(single_use_lifetimes)]`
- line 2: `#![allow(dead_code)]`
- line 3: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/fn-types.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 2.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![deny(single_use_lifetimes)]; #![allow(dead_code)]; #![allow(unused_variables)]
- Representative diagnostics: line 9: `//~ ERROR `'a` only used once` | line 13: `//~^ ERROR return type references lifetime `'a`, which is not constrained by the fn input types`
- Source comments that document intent: line 5: `// Test that we DO warn when lifetime name is used only` | line 6: `// once in a fn argument.` | line 13: `//~^ ERROR return type references lifetime `'a`, which is not constrained by the fn input types`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
