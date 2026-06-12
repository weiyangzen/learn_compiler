# Research: sources/rust/tests/ui/sized-hierarchy/reject-dyn-pointeesized.rs

## Purpose
`reject-dyn-pointeesized.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes type `Foo`, fn `foo`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `type` `Foo` declared as `type Foo = dyn PointeeSized;`
- line 8: `fn` `foo` declared as `fn foo(f: &Foo) {}`
- line 10: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `#![feature(sized_hierarchy)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 3: `use std::marker::PointeeSized`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/reject-dyn-pointeesized.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Sized`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 3.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(sized_hierarchy)]
- Representative diagnostics: line 6: `//~^ ERROR at least one trait is required for an object type` | line 15: `//~^ ERROR at least one trait is required for an object type`
- Source comments that document intent: line 6: `//~^ ERROR at least one trait is required for an object type` | line 15: `//~^ ERROR at least one trait is required for an object type`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
