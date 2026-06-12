# Research: sources/rust/tests/ui/self/arbitrary_self_types_stdlib_pointers.rs

## Purpose
`arbitrary_self_types_stdlib_pointers.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Trait`, fn `by_rc`, fn `by_arc`, fn `by_pin_mut`, fn `by_pin_box`, fn `by_pin_pin_pin_ref`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `trait` `Trait` declared as `trait Trait {`
- line 12: `fn` `by_rc` declared as `fn by_rc(self: Rc<Self>) -> i64;`
- line 13: `fn` `by_arc` declared as `fn by_arc(self: Arc<Self>) -> i64;`
- line 14: `fn` `by_pin_mut` declared as `fn by_pin_mut(self: Pin<&mut Self>) -> i64;`
- line 15: `fn` `by_pin_box` declared as `fn by_pin_box(self: Pin<Box<Self>>) -> i64;`
- line 16: `fn` `by_pin_pin_pin_ref` declared as `fn by_pin_pin_pin_ref(self: Pin<Pin<Pin<&Self>>>) -> i64;`
- line 19: `impl` `Trait for i64` declared as `impl Trait for i64 {`
- line 20: `fn` `by_rc` declared as `fn by_rc(self: Rc<Self>) -> i64 {`
- line 23: `fn` `by_arc` declared as `fn by_arc(self: Arc<Self>) -> i64 {`
- line 26: `fn` `by_pin_mut` declared as `fn by_pin_mut(self: Pin<&mut Self>) -> i64 {`
- line 29: `fn` `by_pin_box` declared as `fn by_pin_box(self: Pin<Box<Self>>) -> i64 {`
- line 32: `fn` `by_pin_pin_pin_ref` declared as `fn by_pin_pin_pin_ref(self: Pin<Pin<Pin<&Self>>>) -> i64 {`
- line 37: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![feature(arbitrary_self_types)]`
- line 3: `#![feature(rustc_attrs)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 39: `assert_eq!(1, rc.by_rc());`
- line 42: `assert_eq!(2, arc.by_arc());`
- line 46: `assert_eq!(3, pin_mut.by_pin_mut());`
- line 49: `assert_eq!(4, pin_box.by_pin_box());`
- line 53: `assert_eq!(5, pin_pin_pin_ref.by_pin_pin_pin_ref());`

## Dependencies
- line 5: `use std::{`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_stdlib_pointers.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Self`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 54 line(s); detected named item count: 13.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(arbitrary_self_types)]; #![feature(rustc_attrs)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
