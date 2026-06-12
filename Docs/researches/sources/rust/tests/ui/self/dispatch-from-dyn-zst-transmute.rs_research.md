# Research: sources/rust/tests/ui/self/dispatch-from-dyn-zst-transmute.rs

## Purpose
`dispatch-from-dyn-zst-transmute.rs` is a Rust compiler UI test for dyn compatibility and dispatch receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `IsSendToken`, struct `Foo`, impl `DispatchFromDyn<Foo<'a, U>> for Foo<'a, T>`, trait `Bar`, fn `f`, impl `Deref for Foo<'_, U>`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `struct` `IsSendToken` declared as `struct IsSendToken<T: ?Sized>(PhantomData<fn(T) -> T>);`
- line 12: `struct` `Foo` declared as `struct Foo<'a, U: ?Sized> {`
- line 17: `impl` `DispatchFromDyn<Foo<'a, U>> for Foo<'a, T>` declared as `impl<'a, T, U> DispatchFromDyn<Foo<'a, U>> for Foo<'a, T>`
- line 23: `trait` `Bar` declared as `trait Bar {`
- line 24: `fn` `f` declared as `fn f(self: Foo<'_, Self>);`
- line 27: `impl` `Deref for Foo<'_, U>` declared as `impl<U: ?Sized> Deref for Foo<'_, U> {`
- line 28: `type` `Target` declared as `type Target = U;`
- line 29: `fn` `deref` declared as `fn deref(&self) -> &U {`
- line 34: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `#![feature(arbitrary_self_types)]`
- line 2: `#![feature(unsize)]`
- line 3: `#![feature(dispatch_from_dyn)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::marker::PhantomData`
- line 6: `use std::marker::Unsize`
- line 7: `use std::ops::DispatchFromDyn`
- line 8: `use std::ops::Deref`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dispatch-from-dyn-zst-transmute.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Self`, `Sized`, `Deref`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 34 line(s); detected named item count: 9.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(arbitrary_self_types)]; #![feature(unsize)]; #![feature(dispatch_from_dyn)]
- Representative diagnostics: line 18: `//~^ ERROR implementing `DispatchFromDyn` does not allow multiple fields to be coerced`
- Source comments that document intent: line 18: `//~^ ERROR implementing `DispatchFromDyn` does not allow multiple fields to be coerced`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
