# Research: sources/rust/tests/ui/single-use-lifetime/one-use-in-fn-argument.rs

## Purpose
`one-use-in-fn-argument.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes fn `a`, struct `Single`, struct `Double`, fn `center`, fn `left`, fn `right`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 8 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `fn` `a` declared as `fn a<'a>(x: &'a u32) { //~ ERROR `'a` only used once`
- line 12: `struct` `Single` declared as `struct Single<'a> { x: &'a u32 }`
- line 13: `struct` `Double` declared as `struct Double<'a, 'b> { f: &'a &'b u32 }`
- line 15: `fn` `center` declared as `fn center<'m>(_: Single<'m>) {} //~ ERROR `'m` only used once`
- line 17: `fn` `left` declared as `fn left<'x, 'y>(foo: Double<'x, 'y>) -> &'x u32 { foo.f } //~ ERROR `'y` only used once`
- line 19: `fn` `right` declared as `fn right<'x, 'y>(foo: Double<'x, 'y>) -> &'y u32 { foo.f } //~ ERROR `'x` only used once`
- line 22: `trait` `Tfv` declared as `pub trait Tfv<'a> {}`
- line 25: `fn` `g` declared as `pub fn g<T: for<'a> Tfv<'a>>() {}`
- line 28: `fn` `h` declared as `pub fn h<'a, S>(_: S)`
- line 33: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/one-use-in-fn-argument.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.

## Test and Build Signals
- Source size: 33 line(s); detected named item count: 10.
- Inline diagnostic expectations: 8 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![deny(single_use_lifetimes)]; #![allow(dead_code)]; #![allow(unused_variables)]
- Representative diagnostics: line 8: `//~ ERROR `'a` only used once` | line 9: `//~^ HELP elide the single-use lifetime` | line 15: `//~ ERROR `'m` only used once` | line 16: `//~^ HELP elide the single-use lifetime` | line 17: `//~ ERROR `'y` only used once`
- Source comments that document intent: line 5: `// Test that we DO warn when lifetime name is used only` | line 6: `// once in a fn argument.` | line 9: `//~^ HELP elide the single-use lifetime` | line 16: `//~^ HELP elide the single-use lifetime`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
