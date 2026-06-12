# Research: sources/rust/tests/ui/single-use-lifetime/anonymous_lifetime_in_impl_trait.rs

## Purpose
`anonymous_lifetime_in_impl_trait.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes fn `foo`, fn `main`. It is driven by //@ revisions: with-gate without-gate, //@ [with-gate] run-rustfix, //@ [without-gate] check-pass, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `fn` `foo` declared as `fn foo<'a>(x: impl IntoIterator<Item = &'a i32>) {`
- line 18: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ revisions: with-gate without-gate`
- line 2: `//@ [with-gate] run-rustfix`
- line 3: `//@ [without-gate] check-pass`
- line 5: `#![cfg_attr(with_gate, feature(anonymous_lifetime_in_impl_trait))]`
- line 7: `#![deny(single_use_lifetimes)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/anonymous_lifetime_in_impl_trait.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 20 line(s); detected named item count: 2.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ revisions: with-gate without-gate; //@ [with-gate] run-rustfix; //@ [without-gate] check-pass
- Attributes/features: #![cfg_attr(with_gate, feature(anonymous_lifetime_in_impl_trait))]; #![deny(single_use_lifetimes)]
- Representative diagnostics: line 12: `//[with-gate]~^ ERROR: lifetime parameter `'a` only used once [single_use_lifetimes]`
- Source comments that document intent: line 9: `// https://github.com/rust-lang/rust/issues/153836` | line 12: `//[with-gate]~^ ERROR: lifetime parameter `'a` only used once [single_use_lifetimes]`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
