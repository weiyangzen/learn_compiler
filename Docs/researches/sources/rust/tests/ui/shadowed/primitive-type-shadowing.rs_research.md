# Research: sources/rust/tests/ui/shadowed/primitive-type-shadowing.rs

## Purpose
`primitive-type-shadowing.rs` is a Rust compiler UI test for name shadowing and namespace resolution validation. Rust UI coverage for name shadowing, visibility, lifetime/type-parameter shadowing, pattern bindings, and primitive/type namespace ambiguity. Its visible test surface includes mod `bar`, trait `QueryId`, const `SOME_PROPERTY`, struct `bool`, impl `QueryId for bool`, const `SOME_PROPERTY`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `mod` `bar` declared as `mod bar {`
- line 7: `trait` `QueryId` declared as `pub trait QueryId {`
- line 8: `const` `SOME_PROPERTY` declared as `const SOME_PROPERTY: bool;`
- line 15: `struct` `bool` declared as `pub struct bool;`
- line 17: `impl` `QueryId for bool` declared as `impl QueryId for bool {`
- line 18: `const` `SOME_PROPERTY` declared as `const SOME_PROPERTY: core::primitive::bool = true;`
- line 21: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 4: `//@ check-pass`
- line 14: `#[allow(non_camel_case_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 12: `use bar::QueryId`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/shadowed` and contributes to the `shadowed` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/shadowed/primitive-type-shadowing.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 21 line(s); detected named item count: 7.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #[allow(non_camel_case_types)]
- Source comments that document intent: line 1: `//! Check that a primitive type can be shadowed by a user-defined type, and the primitive type` | line 2: `//! can still be referenced using its fully qualified path (e.g., `core::primitive::bool`).`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
