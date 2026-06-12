# Research: sources/rust/tests/ui/sized-hierarchy/pretty-print-opaque.rs

## Purpose
`pretty-print-opaque.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Tr`, impl `Tr for u32`, fn `sized`, fn `neg_sized`, fn `metasized`, fn `pointeesized`. It is driven by //@ compile-flags: --crate-type=lib, and its inline markers indicate a compile-fail or diagnostic-shape signal with 6 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `trait` `Tr` declared as `pub trait Tr: PointeeSized {}`
- line 7: `impl` `Tr for u32` declared as `impl Tr for u32 {}`
- line 9: `fn` `sized` declared as `pub fn sized() -> Box<impl Tr + Sized> {`
- line 17: `fn` `neg_sized` declared as `pub fn neg_sized() -> Box<impl Tr + ?Sized> {`
- line 26: `fn` `metasized` declared as `pub fn metasized() -> Box<impl Tr + MetaSized> {`
- line 35: `fn` `pointeesized` declared as `pub fn pointeesized() -> Box<impl Tr + PointeeSized> {`

Directive and attribute surface:
- line 1: `//@ compile-flags: --crate-type=lib`
- line 2: `#![feature(sized_hierarchy)]`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `use std::marker::{MetaSized, PointeeSized}`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/pretty-print-opaque.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `dyn`, `Sized`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 45 line(s); detected named item count: 6.
- Inline diagnostic expectations: 6 marker(s).
- Compiletest directives: //@ compile-flags: --crate-type=lib
- Attributes/features: #![feature(sized_hierarchy)]
- Representative diagnostics: line 21: `//~^ ERROR: the size for values of type `impl Tr + MetaSized` cannot be known` | line 30: `//~^ ERROR: the size for values of type `impl Tr + MetaSized` cannot be known` | line 36: `//~^ ERROR: the size for values of type `impl Tr + PointeeSized` cannot be known` | line 39: `//~^ ERROR: the size for values of type `impl Tr + PointeeSized` cannot be known` | line 41: `//~^ ERROR: the size for values of type `impl Tr + PointeeSized` cannot be known`
- Source comments that document intent: line 21: `//~^ ERROR: the size for values of type `impl Tr + MetaSized` cannot be known` | line 30: `//~^ ERROR: the size for values of type `impl Tr + MetaSized` cannot be known` | line 36: `//~^ ERROR: the size for values of type `impl Tr + PointeeSized` cannot be known` | line 39: `//~^ ERROR: the size for values of type `impl Tr + PointeeSized` cannot be known`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
