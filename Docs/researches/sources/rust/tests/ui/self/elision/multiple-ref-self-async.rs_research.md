# Research: sources/rust/tests/ui/self/elision/multiple-ref-self-async.rs

## Purpose
`multiple-ref-self-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, struct `Wrap`, impl `Deref for Wrap<T, P>`, type `Target`, fn `deref`, impl `Struct`. It is driven by //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 5 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `struct` `Struct` declared as `struct Struct { }`
- line 12: `struct` `Wrap` declared as `struct Wrap<T, P>(T, PhantomData<P>);`
- line 14: `impl` `Deref for Wrap<T, P>` declared as `impl<T, P> Deref for Wrap<T, P> {`
- line 15: `type` `Target` declared as `type Target = T;`
- line 16: `fn` `deref` declared as `fn deref(&self) -> &T { &self.0 }`
- line 19: `impl` `Struct` declared as `impl Struct {`
- line 22: `fn` `wrap_ref_Self_ref_Self` declared as `async fn wrap_ref_Self_ref_Self(self: Wrap<&Self, &Self>, f: &u8) -> &u8 {`
- line 27: `fn` `box_wrap_ref_Self_ref_Self` declared as `async fn box_wrap_ref_Self_ref_Self(self: Box<Wrap<&Self, &Self>>, f: &u32) -> &u32 {`
- line 32: `fn` `pin_wrap_ref_Self_ref_Self` declared as `async fn pin_wrap_ref_Self_ref_Self(self: Pin<Wrap<&Self, &Self>>, f: &u32) -> &u32 {`
- line 37: `fn` `box_box_wrap_ref_Self_ref_Self` declared as `async fn box_box_wrap_ref_Self_ref_Self(self: Box<Box<Wrap<&Self, &Self>>>, f: &u32) -> &u32 {`
- line 42: `fn` `box_pin_wrap_ref_Self_ref_Self` declared as `async fn box_pin_wrap_ref_Self_ref_Self(self: Box<Pin<Wrap<&Self, &Self>>>, f: &u32) -> &u32 {`
- line 48: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ edition:2018`
- line 3: `#![feature(arbitrary_self_types)]`
- line 4: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::marker::PhantomData`
- line 7: `use std::ops::Deref`
- line 8: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/multiple-ref-self-async.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `lifetime`, `async`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 48 line(s); detected named item count: 12.
- Inline diagnostic expectations: 5 marker(s).
- Compiletest directives: //@ edition:2018
- Attributes/features: #![feature(arbitrary_self_types)]; #![allow(non_snake_case)]
- Representative diagnostics: line 23: `//~^ ERROR missing lifetime specifier` | line 28: `//~^ ERROR missing lifetime specifier` | line 33: `//~^ ERROR missing lifetime specifier` | line 38: `//~^ ERROR missing lifetime specifier` | line 43: `//~^ ERROR missing lifetime specifier`
- Source comments that document intent: line 20: `// Test using multiple `&Self`:` | line 23: `//~^ ERROR missing lifetime specifier` | line 28: `//~^ ERROR missing lifetime specifier` | line 33: `//~^ ERROR missing lifetime specifier`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
