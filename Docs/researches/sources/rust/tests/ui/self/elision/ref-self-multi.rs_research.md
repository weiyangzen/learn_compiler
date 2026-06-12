# Research: sources/rust/tests/ui/self/elision/ref-self-multi.rs

## Purpose
`ref-self-multi.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, struct `Wrap`, impl `Deref for Wrap<T, P>`, type `Target`, fn `deref`, impl `Struct`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Struct` declared as `struct Struct { }`
- line 10: `struct` `Wrap` declared as `struct Wrap<T, P>(T, PhantomData<P>);`
- line 12: `impl` `Deref for Wrap<T, P>` declared as `impl<T, P> Deref for Wrap<T, P> {`
- line 13: `type` `Target` declared as `type Target = T;`
- line 14: `fn` `deref` declared as `fn deref(&self) -> &T { &self.0 }`
- line 17: `impl` `Struct` declared as `impl Struct {`
- line 18: `fn` `ref_box_ref_Self` declared as `fn ref_box_ref_Self(self: &Box<&Self>, f: &u32) -> &u32 {`
- line 23: `fn` `ref_wrap_ref_Self` declared as `fn ref_wrap_ref_Self(self: &Wrap<&Self, u32>, f: &u32) -> &u32 {`
- line 29: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `#![feature(arbitrary_self_types)]`
- line 2: `#![allow(non_snake_case)]`
- line 3: `#![allow(unused)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::marker::PhantomData`
- line 6: `use std::ops::Deref`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-self-multi.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `lifetime`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 29 line(s); detected named item count: 9.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(arbitrary_self_types)]; #![allow(non_snake_case)]; #![allow(unused)]
- Representative diagnostics: line 19: `//~^ ERROR missing lifetime specifier` | line 24: `//~^ ERROR missing lifetime specifier`
- Source comments that document intent: line 19: `//~^ ERROR missing lifetime specifier` | line 24: `//~^ ERROR missing lifetime specifier`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
