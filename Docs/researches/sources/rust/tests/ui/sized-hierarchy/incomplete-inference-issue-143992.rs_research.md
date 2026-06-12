# Research: sources/rust/tests/ui/sized-hierarchy/incomplete-inference-issue-143992.rs

## Purpose
`incomplete-inference-issue-143992.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes trait `Trait`, type `Assoc`, trait `OtherTrait`, fn `new`, fn `function`. It is driven by //@ check-pass, //@ compile-flags: --crate-type=lib, //@ revisions: current next, //@ ignore-compare-mode-next-solver (explicit revisions), and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `trait` `Trait` declared as `pub trait Trait {`
- line 13: `type` `Assoc` declared as `type Assoc<G>: OtherTrait<G>;`
- line 16: `trait` `OtherTrait` declared as `pub trait OtherTrait<R> {`
- line 17: `fn` `new` declared as `fn new(r: R) -> R {`
- line 22: `fn` `function` declared as `pub fn function<T: Trait>()`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/incomplete-inference-issue-143992.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `Sized`.

## Test and Build Signals
- Source size: 27 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ compile-flags: --crate-type=lib; //@ revisions: current next; //@ ignore-compare-mode-next-solver (explicit revisions); //@[next] compile-flags: -Znext-solver
- Source comments that document intent: line 7: `// Test that we avoid incomplete inference when normalizing. Without this,` | line 8: `// `Trait`'s implicit `MetaSized` supertrait requires proving `T::Assoc<_>: MetaSized`` | line 9: `// before checking the `new` arguments, resulting in eagerly constraining the inference` | line 10: `// var to `u32`. This is undesirable and would breaking code.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
