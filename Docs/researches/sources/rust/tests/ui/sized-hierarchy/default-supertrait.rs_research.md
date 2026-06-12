# Research: sources/rust/tests/ui/sized-hierarchy/default-supertrait.rs

## Purpose
`default-supertrait.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Sized_`, trait `NegSized`, trait `MetaSized_`, trait `NegMetaSized`, trait `PointeeSized_`, trait `NegPointeeSized`. It is driven by //@ check-fail, and its inline markers indicate a compile-fail or diagnostic-shape signal with 13 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `trait` `Sized_` declared as `trait Sized_: Sized { }`
- line 8: `trait` `NegSized` declared as `trait NegSized: ?Sized { }`
- line 11: `trait` `MetaSized_` declared as `trait MetaSized_: MetaSized { }`
- line 13: `trait` `NegMetaSized` declared as `trait NegMetaSized: ?MetaSized { }`
- line 19: `trait` `PointeeSized_` declared as `trait PointeeSized_: PointeeSized { }`
- line 21: `trait` `NegPointeeSized` declared as `trait NegPointeeSized: ?PointeeSized { }`
- line 27: `trait` `Bare` declared as `trait Bare {}`
- line 29: `fn` `requires_sized` declared as `fn requires_sized<T: Sized>() {}`
- line 30: `fn` `requires_metasized` declared as `fn requires_metasized<T: MetaSized>() {}`
- line 31: `fn` `requires_pointeesized` declared as `fn requires_pointeesized<T: PointeeSized>() {}`
- line 33: `fn` `with_sized_supertrait` declared as `fn with_sized_supertrait<T: PointeeSized + Sized_>() {`
- line 39: `fn` `with_metasized_supertrait` declared as `fn with_metasized_supertrait<T: PointeeSized + MetaSized_>() {`
- line 47: `fn` `with_pointeesized_supertrait` declared as `fn with_pointeesized_supertrait<T: PointeeSized + PointeeSized_>() {`
- line 56: `fn` `with_bare_trait` declared as `fn with_bare_trait<T: PointeeSized + Bare>() {`
- line 63: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-fail`
- line 2: `#![feature(sized_hierarchy)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `use std::marker::{MetaSized, PointeeSized}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/default-supertrait.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Sized`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 63 line(s); detected named item count: 15.
- Inline diagnostic expectations: 13 marker(s).
- Compiletest directives: //@ check-fail
- Attributes/features: #![feature(sized_hierarchy)]
- Representative diagnostics: line 9: `//~^ ERROR relaxed bounds are not permitted in supertrait bounds` | line 14: `//~^ ERROR relaxed bounds are not permitted in supertrait bounds` | line 15: `//~| ERROR bound modifier `?` can only be applied to `Sized`` | line 16: `//~| ERROR bound modifier `?` can only be applied to `Sized`` | line 17: `//~| ERROR bound modifier `?` can only be applied to `Sized``
- Source comments that document intent: line 9: `//~^ ERROR relaxed bounds are not permitted in supertrait bounds` | line 14: `//~^ ERROR relaxed bounds are not permitted in supertrait bounds` | line 15: `//~| ERROR bound modifier `?` can only be applied to `Sized`` | line 16: `//~| ERROR bound modifier `?` can only be applied to `Sized``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
