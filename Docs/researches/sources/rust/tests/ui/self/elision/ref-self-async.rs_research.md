# Research: sources/rust/tests/ui/self/elision/ref-self-async.rs

## Purpose
`ref-self-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, struct `Wrap`, impl `Deref for Wrap<T, P>`, type `Target`, fn `deref`, impl `Struct`. It is driven by //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `struct` `Struct` declared as `struct Struct { }`
- line 12: `struct` `Wrap` declared as `struct Wrap<T, P>(T, PhantomData<P>);`
- line 14: `impl` `Deref for Wrap<T, P>` declared as `impl<T, P> Deref for Wrap<T, P> {`
- line 15: `type` `Target` declared as `type Target = T;`
- line 16: `fn` `deref` declared as `fn deref(&self) -> &T { &self.0 }`
- line 19: `impl` `Struct` declared as `impl Struct {`
- line 22: `fn` `ref_self` declared as `async fn ref_self(&self, f: &u32) -> &u32 {`
- line 29: `fn` `ref_Self` declared as `async fn ref_Self(self: &Self, f: &u32) -> &u32 {`
- line 34: `fn` `box_ref_Self` declared as `async fn box_ref_Self(self: Box<&Self>, f: &u32) -> &u32 {`
- line 39: `fn` `pin_ref_Self` declared as `async fn pin_ref_Self(self: Pin<&Self>, f: &u32) -> &u32 {`
- line 44: `fn` `box_box_ref_Self` declared as `async fn box_box_ref_Self(self: Box<Box<&Self>>, f: &u32) -> &u32 {`
- line 49: `fn` `box_pin_ref_Self` declared as `async fn box_pin_ref_Self(self: Box<Pin<&Self>>, f: &u32) -> &u32 {`
- line 54: `fn` `wrap_ref_Self_Self` declared as `async fn wrap_ref_Self_Self(self: Wrap<&Self, Self>, f: &u8) -> &u8 {`
- line 60: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ edition:2018`
- line 3: `#![allow(non_snake_case)]`
- line 4: `#![feature(arbitrary_self_types)]`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-self-async.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `lifetime`, `async`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 60 line(s); detected named item count: 14.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: //@ edition:2018
- Attributes/features: #![allow(non_snake_case)]; #![feature(arbitrary_self_types)]
- Representative diagnostics: line 24: `//~^ ERROR lifetime may not live long enough` | line 31: `//~^ ERROR lifetime may not live long enough` | line 36: `//~^ ERROR lifetime may not live long enough` | line 41: `//~^ ERROR lifetime may not live long enough` | line 46: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 20: `// Test using `&self` sugar:` | line 24: `//~^ ERROR lifetime may not live long enough` | line 27: `// Test using `&Self` explicitly:` | line 31: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
