# Research: sources/rust/tests/ui/self/arbitrary_self_types_trait.rs

## Purpose
`arbitrary_self_types_trait.rs` is a Rust compiler UI test for arbitrary self type receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Trait`, fn `trait_method`, impl `Trait for Vec<i32>`, fn `trait_method`, fn `main`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `trait` `Trait` declared as `trait Trait {`
- line 7: `fn` `trait_method` declared as `fn trait_method<'a>(self: &'a Box<Rc<Self>>) -> &'a [i32];`
- line 10: `impl` `Trait for Vec<i32>` declared as `impl Trait for Vec<i32> {`
- line 11: `fn` `trait_method` declared as `fn trait_method<'a>(self: &'a Box<Rc<Self>>) -> &'a [i32] {`
- line 16: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(unused_allocation)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 19: `assert_eq!(&[1, 2, 3], Box::new(Rc::new(v)).trait_method());`

## Dependencies
- line 4: `use std::rc::Rc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/arbitrary_self_types_trait.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 20 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(unused_allocation)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
