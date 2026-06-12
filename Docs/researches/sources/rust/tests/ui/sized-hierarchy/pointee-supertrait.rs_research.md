# Research: sources/rust/tests/ui/sized-hierarchy/pointee-supertrait.rs

## Purpose
`pointee-supertrait.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Bar`, type `Foo`, struct `Foo`, impl `PartialEq<Foo<'b, T>> for Foo<'a, T>`, fn `eq`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `trait` `Bar` declared as `pub trait Bar<'a> {`
- line 11: `type` `Foo` declared as `type Foo;`
- line 14: `struct` `Foo` declared as `pub struct Foo<'a, T: Bar<'a>> {`
- line 18: `impl` `PartialEq<Foo<'b, T>> for Foo<'a, T>` declared as `impl<'a, 'b, T> PartialEq<Foo<'b, T>> for Foo<'a, T>`
- line 23: `fn` `eq` declared as `fn eq(&self, _: &Foo<'b, T>) -> bool {`
- line 28: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `#![feature(sized_hierarchy)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 8: `use std::marker::PhantomData`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/pointee-supertrait.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Sized`, `PointeeSized`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 28 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![feature(sized_hierarchy)]
- Source comments that document intent: line 4: `// This is a reduction of some code in `library/core/src/cmp.rs` that would ICE if a default` | line 5: `// `Pointee` bound is added - motivating the current status quo of `PointeeSized` being syntactic` | line 6: `// sugar for an absense of any bounds whatsoever.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
