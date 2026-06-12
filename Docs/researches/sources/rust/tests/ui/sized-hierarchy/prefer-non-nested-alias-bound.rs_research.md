# Research: sources/rust/tests/ui/sized-hierarchy/prefer-non-nested-alias-bound.rs

## Purpose
`prefer-non-nested-alias-bound.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `OtherTrait`, type `Assoc`, trait `Trait`, type `Assoc`, fn `impls_sized`, fn `foo`. It is driven by //@ check-pass, //@ compile-flags: --crate-type=lib, //@ revisions: current next, //@ ignore-compare-mode-next-solver (explicit revisions), and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `trait` `OtherTrait` declared as `trait OtherTrait<'a> {`
- line 13: `type` `Assoc` declared as `type Assoc: ?Sized;`
- line 16: `trait` `Trait` declared as `trait Trait`
- line 20: `type` `Assoc` declared as `type Assoc: for<'a> OtherTrait<'a>;`
- line 23: `fn` `impls_sized` declared as `fn impls_sized<T: Sized>() {}`
- line 24: `fn` `foo` declared as `fn foo<'a, T>()`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `//@ compile-flags: --crate-type=lib`
- line 3: `//@ revisions: current next`
- line 4: `//@ ignore-compare-mode-next-solver (explicit revisions)`
- line 5: `//@[next] compile-flags: -Znext-solver`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/prefer-non-nested-alias-bound.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `Self`, `Sized`.

## Test and Build Signals
- Source size: 30 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ compile-flags: --crate-type=lib; //@ revisions: current next; //@ ignore-compare-mode-next-solver (explicit revisions); //@[next] compile-flags: -Znext-solver
- Source comments that document intent: line 7: `// Since #120752, also get alias-bound candidates from a nested self-type, so prefering` | line 8: `// alias-bound over where-bound candidates can be incorrect. This test checks that case and that` | line 9: `// we prefer non-nested alias-bound candidates over where-bound candidates over nested alias-bound` | line 10: `// candidates.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
