# Research: sources/rust/tests/ui/self/dyn-dispatch-requires-supertrait.rs

## Purpose
`dyn-dispatch-requires-supertrait.rs` is a Rust compiler UI test for dyn compatibility and dispatch receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `MyTrait`, struct `MyArc`, impl `Deref for MyArc<T>`, type `Target`, fn `deref`, trait `MyOtherTrait`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `trait` `MyTrait` declared as `trait MyTrait {}`
- line 14: `struct` `MyArc` declared as `struct MyArc<T>`
- line 21: `impl` `Deref for MyArc<T>` declared as `impl<T: MyTrait + ?Sized> Deref for MyArc<T> {`
- line 22: `type` `Target` declared as `type Target = T;`
- line 23: `fn` `deref` declared as `fn deref(&self) -> &T {`
- line 32: `trait` `MyOtherTrait` declared as `trait MyOtherTrait: MyTrait {`
- line 33: `fn` `foo` declared as `fn foo(self: MyArc<Self>);`
- line 36: `fn` `test` declared as `fn test(_: MyArc<dyn MyOtherTrait>) {}`
- line 38: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 3: `#![feature(derive_coerce_pointee)]`
- line 4: `#![feature(arbitrary_self_types)]`
- line 12: `#[derive(CoercePointee)]`
- line 13: `#[repr(transparent)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::ops::Deref`
- line 7: `use std::marker::CoercePointee`
- line 8: `use std::sync::Arc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dyn-dispatch-requires-supertrait.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Self`, `Sized`, `Deref`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![feature(derive_coerce_pointee)]; #![feature(arbitrary_self_types)]; #[derive(CoercePointee)]; #[repr(transparent)]
- Source comments that document intent: line 28: `// Proving that `MyArc<Self>` is dyn-dispatchable requires proving `MyArc<T>` implements` | line 29: `// `DispatchFromDyn<MyArc<U>>`. The `DispatchFromDyn` impl that is generated from the` | line 30: `// `CoercePointee` implementation requires the pointee impls `MyTrait`, but previously we` | line 31: `// were only assuming the pointee impl'd `MyOtherTrait`. Elaboration comes to the rescue here.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
