# Research: sources/rust/tests/ui/self/dispatch_from_dyn_zst.rs

## Purpose
`dispatch_from_dyn_zst.rs` is a Rust compiler UI test for dyn compatibility and dispatch receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Zst`, struct `NestedZst`, struct `WithUnit`, impl `DispatchFromDyn<WithUnit<U>> for WithUnit<T>`, struct `WithPhantom`, impl `DispatchFromDyn<WithPhantom<U>> for WithPhantom<T>`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `struct` `Zst` declared as `struct Zst;`
- line 13: `struct` `NestedZst` declared as `struct NestedZst(PhantomData<()>, Zst);`
- line 16: `struct` `WithUnit` declared as `struct WithUnit<T: ?Sized>(Box<T>, ());`
- line 17: `impl` `DispatchFromDyn<WithUnit<U>> for WithUnit<T>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<WithUnit<U>> for WithUnit<T>`
- line 20: `struct` `WithPhantom` declared as `struct WithPhantom<T: ?Sized>(Box<T>, PhantomData<()>);`
- line 21: `impl` `DispatchFromDyn<WithPhantom<U>> for WithPhantom<T>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<WithPhantom<U>> for WithPhantom<T>`
- line 24: `struct` `WithNever` declared as `struct WithNever<T: ?Sized>(Box<T>, !);`
- line 25: `impl` `DispatchFromDyn<WithNever<U>> for WithNever<T>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<WithNever<U>> for WithNever<T>`
- line 28: `struct` `WithZst` declared as `struct WithZst<T: ?Sized>(Box<T>, Zst);`
- line 29: `impl` `DispatchFromDyn<WithZst<U>> for WithZst<T>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<WithZst<U>> for WithZst<T>`
- line 32: `struct` `WithNestedZst` declared as `struct WithNestedZst<T: ?Sized>(Box<T>, NestedZst);`
- line 33: `impl` `DispatchFromDyn<WithNestedZst<U>> for WithNestedZst<T>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<WithNestedZst<U>> for WithNestedZst<T>`
- line 37: `struct` `Generic` declared as `struct Generic<T: ?Sized, A>(Box<T>, A);`
- line 38: `impl` `DispatchFromDyn<Generic<U, ()>> for Generic<T, ()>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<Generic<U, ()>> for Generic<T, ()>`
- line 40: `impl` `DispatchFromDyn<Generic<U, PhantomData<()>>>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<Generic<U, PhantomData<()>>>`
- line 43: `impl` `DispatchFromDyn<Generic<U, !>> for Generic<T, !>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<Generic<U, !>> for Generic<T, !>`
- line 45: `impl` `DispatchFromDyn<Generic<U, Zst>> for Generic<T, Zst>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<Generic<U, Zst>> for Generic<T, Zst>`
- line 47: `impl` `DispatchFromDyn<Generic<U, NestedZst>> for Generic<T, NestedZst>` declared as `impl<T: ?Sized, U: ?Sized> DispatchFromDyn<Generic<U, NestedZst>> for Generic<T, NestedZst>`
- ... 1 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 3: `#![feature(unsize, dispatch_from_dyn, never_type)]`
- line 5: `#![allow(dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 7: `use std::{`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dispatch_from_dyn_zst.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Sized`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 51 line(s); detected named item count: 19.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(unsize, dispatch_from_dyn, never_type)]; #![allow(dead_code)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
