# Research: sources/rust/tests/ui/sized-hierarchy/alias-bounds.rs

## Purpose
`alias-bounds.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Id`, type `This`, impl `Id for T`, type `This`, fn `requires_metasized`, fn `foo`. It is driven by //@ check-pass, //@ compile-flags: --crate-type=lib, //@ revisions: old next, //@[next] compile-flags: -Znext-solver, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `trait` `Id` declared as `trait Id: PointeeSized {`
- line 10: `type` `This` declared as `type This: PointeeSized;`
- line 13: `impl` `Id for T` declared as `impl<T: PointeeSized> Id for T {`
- line 14: `type` `This` declared as `type This = T;`
- line 17: `fn` `requires_metasized` declared as `fn requires_metasized<T: MetaSized>() {}`
- line 19: `fn` `foo` declared as `fn foo<T>()`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `//@ compile-flags: --crate-type=lib`
- line 3: `//@ revisions: old next`
- line 4: `//@[next] compile-flags: -Znext-solver`
- line 5: `#![feature(sized_hierarchy)]`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 7: `use std::marker::{PointeeSized, MetaSized}`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/alias-bounds.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Sized`, `PointeeSized`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 28 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ compile-flags: --crate-type=lib; //@ revisions: old next; //@[next] compile-flags: -Znext-solver
- Attributes/features: #![feature(sized_hierarchy)]
- Source comments that document intent: line 24: `// `T: Sized` from where bounds (`T: PointeeSized` removes any default bounds and` | line 25: `// `<T as Id>::This: Sized` normalizes to `T: Sized`). This should trivially satisfy` | line 26: `// `T: MetaSized`.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
