# Research: sources/rust/tests/ui/self/dispatch-from-dyn-zst-transmute-zst-nonzst.rs

## Purpose
`dispatch-from-dyn-zst-transmute-zst-nonzst.rs` is a Rust compiler UI test for dyn compatibility and dispatch receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Dispatchable`, impl `DispatchFromDyn<Dispatchable<U, i32>> for Dispatchable<T, ()>`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `struct` `Dispatchable` declared as `struct Dispatchable<T: ?Sized, Z> {`
- line 17: `impl` `DispatchFromDyn<Dispatchable<U, i32>> for Dispatchable<T, ()>` declared as `impl<T, U> DispatchFromDyn<Dispatchable<U, i32>> for Dispatchable<T, ()>`
- line 25: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 5: `#![feature(arbitrary_self_types)]`
- line 6: `#![feature(unsize)]`
- line 7: `#![feature(dispatch_from_dyn)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 9: `use std::marker::Unsize`
- line 10: `use std::ops::DispatchFromDyn`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dispatch-from-dyn-zst-transmute-zst-nonzst.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Sized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 25 line(s); detected named item count: 3.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(arbitrary_self_types)]; #![feature(unsize)]; #![feature(dispatch_from_dyn)]
- Representative diagnostics: line 18: `//~^ ERROR implementing `DispatchFromDyn` does not allow multiple fields to be coerced`
- Source comments that document intent: line 1: `// We used to allow erroneous `DispatchFromDyn` impls whose RHS type contained` | line 2: `// fields that weren't ZSTs. I don't believe this was possible to abuse, but` | line 3: `// it's at least nice to give users better errors.` | line 18: `//~^ ERROR implementing `DispatchFromDyn` does not allow multiple fields to be coerced`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
