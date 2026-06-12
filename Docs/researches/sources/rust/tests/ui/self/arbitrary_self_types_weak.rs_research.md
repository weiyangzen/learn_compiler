# Research: sources/rust/tests/ui/self/arbitrary_self_types_weak.rs

## Purpose
`arbitrary_self_types_weak.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `A`, impl `A`, fn `m`, fn `n`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `struct` `A` declared as `struct A;`
- line 5: `impl` `A` declared as `impl A {`
- line 6: `fn` `m` declared as `fn m(self: std::rc::Weak<Self>) {}`
- line 8: `fn` `n` declared as `fn n(self: std::sync::Weak<Self>) {}`
- line 12: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `#![feature(arbitrary_self_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_weak.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 13 line(s); detected named item count: 5.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(arbitrary_self_types)]
- Representative diagnostics: line 7: `//~^ ERROR: invalid `self` parameter type` | line 9: `//~^ ERROR: invalid `self` parameter type`
- Source comments that document intent: line 7: `//~^ ERROR: invalid `self` parameter type` | line 9: `//~^ ERROR: invalid `self` parameter type`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
