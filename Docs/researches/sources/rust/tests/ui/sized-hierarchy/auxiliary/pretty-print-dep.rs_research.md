# Research: sources/rust/tests/ui/sized-hierarchy/auxiliary/pretty-print-dep.rs

## Purpose
`pretty-print-dep.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `SizedTr`, impl `SizedTr for T`, trait `NegSizedTr`, impl `NegSizedTr for T`, trait `MetaSizedTr`, impl `MetaSizedTr for T`. It is driven by default compiletest behavior, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `trait` `SizedTr` declared as `pub trait SizedTr {}`
- line 7: `impl` `SizedTr for T` declared as `impl<T: Sized> SizedTr for T {}`
- line 9: `trait` `NegSizedTr` declared as `pub trait NegSizedTr {}`
- line 11: `impl` `NegSizedTr for T` declared as `impl<T: ?Sized> NegSizedTr for T {}`
- line 13: `trait` `MetaSizedTr` declared as `pub trait MetaSizedTr {}`
- line 15: `impl` `MetaSizedTr for T` declared as `impl<T: MetaSized> MetaSizedTr for T {}`
- line 17: `trait` `PointeeSizedTr` declared as `pub trait PointeeSizedTr: PointeeSized {}`
- line 19: `impl` `PointeeSizedTr for T` declared as `impl<T: PointeeSized> PointeeSizedTr for T {}`

Directive and attribute surface:
- line 1: `#![feature(sized_hierarchy)]`

## Control Flow
This auxiliary crate is declaration-centered. Compiletest builds it before a dependent UI test, so the important flow is crate compilation, metadata emission, and later cross-crate lookup rather than standalone execution.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 3: `use std::marker::{MetaSized, PointeeSized}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy/auxiliary` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/auxiliary/pretty-print-dep.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- As an auxiliary file, it is consumed by another listed or adjacent UI test rather than serving only as a standalone test entry.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Sized`, `PointeeSized`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 19 line(s); detected named item count: 8.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(sized_hierarchy)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
