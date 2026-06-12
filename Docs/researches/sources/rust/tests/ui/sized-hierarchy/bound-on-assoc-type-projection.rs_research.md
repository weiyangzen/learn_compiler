# Research: sources/rust/tests/ui/sized-hierarchy/bound-on-assoc-type-projection.rs

## Purpose
`bound-on-assoc-type-projection.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `FalseDeref`, type `Target`, trait `Bar`, fn `foo`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `trait` `FalseDeref` declared as `trait FalseDeref {`
- line 9: `type` `Target` declared as `type Target: std::marker::PointeeSized;`
- line 12: `trait` `Bar` declared as `trait Bar {}`
- line 14: `fn` `foo` declared as `fn foo<T: FalseDeref>()`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `#![crate_type = "lib"]`
- line 3: `#![feature(sized_hierarchy)]`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/bound-on-assoc-type-projection.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Sized`, `Deref`, `PointeeSized`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 18 line(s); detected named item count: 4.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![crate_type = "lib"]; #![feature(sized_hierarchy)]
- Source comments that document intent: line 5: `// Tests that a bound on an associated type projection, of a trait with a sizedness bound, will be` | line 6: `// elaborated.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
