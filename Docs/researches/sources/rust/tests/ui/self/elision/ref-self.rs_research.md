# Research: sources/rust/tests/ui/self/elision/ref-self.rs

## Purpose
`ref-self.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, struct `Wrap`, impl `Deref for Wrap<T, P>`, type `Target`, fn `deref`, impl `Struct`. It is driven by //@ run-rustfix, //@ edition:2018, and its inline markers indicate a compile-fail or diagnostic-shape signal with 8 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `struct` `Struct` declared as `struct Struct {}`
- line 13: `struct` `Wrap` declared as `struct Wrap<T, P>(T, PhantomData<P>);`
- line 15: `impl` `Deref for Wrap<T, P>` declared as `impl<T, P> Deref for Wrap<T, P> {`
- line 16: `type` `Target` declared as `type Target = T;`
- line 17: `fn` `deref` declared as `fn deref(&self) -> &T {`
- line 22: `impl` `Struct` declared as `impl Struct {`
- line 25: `fn` `ref_self` declared as `fn ref_self(&self, f: &u32) -> &u32 {`
- line 32: `fn` `ref_Self` declared as `fn ref_Self(self: &Self, f: &u32) -> &u32 {`
- line 37: `fn` `box_ref_Self` declared as `fn box_ref_Self(self: Box<&Self>, f: &u32) -> &u32 {`
- line 42: `fn` `pin_ref_Self` declared as `fn pin_ref_Self(self: Pin<&Self>, f: &u32) -> &u32 {`
- line 47: `fn` `box_box_ref_Self` declared as `fn box_box_ref_Self(self: Box<Box<&Self>>, f: &u32) -> &u32 {`
- line 52: `fn` `box_pin_ref_Self` declared as `fn box_pin_ref_Self(self: Box<Pin<&Self>>, f: &u32) -> &u32 {`
- line 57: `fn` `wrap_ref_Self_Self` declared as `fn wrap_ref_Self_Self(self: Wrap<&Self, Self>, f: &u8) -> &u8 {`
- line 62: `fn` `ref_box_Self` declared as `fn ref_box_Self(self: &Box<Self>, f: &u32) -> &u32 {`
- line 68: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ run-rustfix`
- line 2: `//@ edition:2018`
- line 4: `#![feature(arbitrary_self_types)]`
- line 5: `#![allow(non_snake_case, dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 7: `use std::marker::PhantomData`
- line 8: `use std::ops::Deref`
- line 9: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-self.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `lifetime`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 68 line(s); detected named item count: 15.
- Inline diagnostic expectations: 8 marker(s).
- Compiletest directives: //@ run-rustfix; //@ edition:2018
- Attributes/features: #![feature(arbitrary_self_types)]; #![allow(non_snake_case, dead_code)]
- Representative diagnostics: line 27: `//~^ ERROR lifetime may not live long enough` | line 34: `//~^ ERROR lifetime may not live long enough` | line 39: `//~^ ERROR lifetime may not live long enough` | line 44: `//~^ ERROR lifetime may not live long enough` | line 49: `//~^ ERROR lifetime may not live long enough`
- Source comments that document intent: line 23: `// Test using `&self` sugar:` | line 27: `//~^ ERROR lifetime may not live long enough` | line 30: `// Test using `&Self` explicitly:` | line 34: `//~^ ERROR lifetime may not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
