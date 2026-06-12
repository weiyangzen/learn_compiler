# Research: sources/rust/tests/ui/sized-hierarchy/default-bound.rs

## Purpose
`default-bound.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes fn `bare`, fn `sized`, fn `neg_sized`, fn `metasized`, fn `neg_metasized`, fn `pointeesized`. It is driven by //@ check-fail, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `fn` `bare` declared as `fn bare<T>() {}`
- line 9: `fn` `sized` declared as `fn sized<T: Sized>() {}`
- line 11: `fn` `neg_sized` declared as `fn neg_sized<T: ?Sized>() {}`
- line 14: `fn` `metasized` declared as `fn metasized<T: MetaSized>() {}`
- line 16: `fn` `neg_metasized` declared as `fn neg_metasized<T: ?MetaSized>() {}`
- line 20: `fn` `pointeesized` declared as `fn pointeesized<T: PointeeSized>() { }`
- line 22: `fn` `neg_pointeesized` declared as `fn neg_pointeesized<T: ?PointeeSized>() { }`
- line 26: `fn` `main` declared as `fn main() {`
- line 39: `type` `Foo` declared as `type Foo;`

Directive and attribute surface:
- line 1: `//@ check-fail`
- line 2: `#![feature(extern_types, sized_hierarchy)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `use std::marker::{MetaSized, PointeeSized}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/default-bound.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `Sized`, `extern`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 49 line(s); detected named item count: 9.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: //@ check-fail
- Attributes/features: #![feature(extern_types, sized_hierarchy)]
- Representative diagnostics: line 17: `//~^ ERROR bound modifier `?` can only be applied to `Sized`` | line 23: `//~^ ERROR bound modifier `?` can only be applied to `Sized`` | line 30: `//~^ ERROR the size for values of type `[u8]` cannot be known at compilation time` | line 32: `//~^ ERROR the size for values of type `[u8]` cannot be known at compilation time` | line 43: `//~^ ERROR the size for values of type `main::Foo` cannot be known`
- Source comments that document intent: line 17: `//~^ ERROR bound modifier `?` can only be applied to `Sized`` | line 23: `//~^ ERROR bound modifier `?` can only be applied to `Sized`` | line 27: `// Functions which should have a `T: Sized` bound - check for an error given a non-Sized type:` | line 30: `//~^ ERROR the size for values of type `[u8]` cannot be known at compilation time`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
