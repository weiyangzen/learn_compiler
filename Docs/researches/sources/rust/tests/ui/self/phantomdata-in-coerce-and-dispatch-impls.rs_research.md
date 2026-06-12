# Research: sources/rust/tests/ui/self/phantomdata-in-coerce-and-dispatch-impls.rs

## Purpose
`phantomdata-in-coerce-and-dispatch-impls.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Mirror`, type `Assoc`, impl `Mirror for T`, type `Assoc`, struct `W`, impl `CoerceUnsized<W<U>> for W<T> where T: Unsize<U>`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `trait` `Mirror` declared as `trait Mirror {`
- line 10: `type` `Assoc` declared as `type Assoc;`
- line 12: `impl` `Mirror for T` declared as `impl<T> Mirror for T {`
- line 13: `type` `Assoc` declared as `type Assoc = T;`
- line 16: `struct` `W` declared as `struct W<T: 'static> {`
- line 21: `impl` `CoerceUnsized<W<U>> for W<T> where T: Unsize<U>` declared as `impl<T, U> CoerceUnsized<W<U>> for W<T> where T: Unsize<U> {}`
- line 23: `impl` `DispatchFromDyn<W<U>> for W<T> where T: Unsize<U>` declared as `impl<T, U> DispatchFromDyn<W<U>> for W<T> where T: Unsize<U> {}`
- line 25: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 3: `#![feature(coerce_unsized, dispatch_from_dyn, unsize)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::marker::Unsize`
- line 6: `use std::ops::{CoerceUnsized, DispatchFromDyn}`
- line 7: `use std::marker::PhantomData`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/phantomdata-in-coerce-and-dispatch-impls.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 25 line(s); detected named item count: 8.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![feature(coerce_unsized, dispatch_from_dyn, unsize)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
