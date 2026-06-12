# Research: sources/rust/tests/ui/self/arbitrary_self_types_trait_receiver_trait.rs

## Purpose
`arbitrary_self_types_trait_receiver_trait.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `SmartPtr`, impl `std::ops::Receiver for SmartPtr<T>`, type `Target`, trait `Trait`, fn `trait_method`, impl `Trait for Vec<i32>`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `SmartPtr` declared as `struct SmartPtr<T: ?Sized>(T);`
- line 7: `impl` `std::ops::Receiver for SmartPtr<T>` declared as `impl<T: ?Sized> std::ops::Receiver for SmartPtr<T> {`
- line 8: `type` `Target` declared as `type Target = T;`
- line 11: `trait` `Trait` declared as `trait Trait {`
- line 12: `fn` `trait_method` declared as `fn trait_method<'a>(self: &'a Box<SmartPtr<Self>>) -> &'a [i32];`
- line 15: `impl` `Trait for Vec<i32>` declared as `impl Trait for Vec<i32> {`
- line 16: `fn` `trait_method` declared as `fn trait_method<'a>(self: &'a Box<SmartPtr<Self>>) -> &'a [i32] {`
- line 21: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![feature(arbitrary_self_types)]`
- line 3: `#![allow(unused_allocation)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 24: `assert_eq!(&[1, 2, 3], Box::new(SmartPtr(v)).trait_method());`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_trait_receiver_trait.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `Sized`, `Receiver`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 25 line(s); detected named item count: 8.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(arbitrary_self_types)]; #![allow(unused_allocation)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
