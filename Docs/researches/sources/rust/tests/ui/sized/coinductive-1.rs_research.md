# Research: sources/rust/tests/ui/sized/coinductive-1.rs

## Purpose
`coinductive-1.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes struct `Node`, trait `Trait`, type `Assoc`, impl `Trait<T> for Vec<()>`, type `Assoc`, fn `main`. It is driven by //@ check-pass, //@ revisions: current next, //@ ignore-compare-mode-next-solver (explicit revisions), //@[next] compile-flags: -Znext-solver, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `Node` declared as `struct Node<C: Trait<Self>>(C::Assoc);`
- line 7: `trait` `Trait` declared as `trait Trait<T> {`
- line 8: `type` `Assoc` declared as `type Assoc;`
- line 11: `impl` `Trait<T> for Vec<()>` declared as `impl<T> Trait<T> for Vec<()> {`
- line 12: `type` `Assoc` declared as `type Assoc = Vec<T>;`
- line 15: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `//@ revisions: current next`
- line 3: `//@ ignore-compare-mode-next-solver (explicit revisions)`
- line 4: `//@[next] compile-flags: -Znext-solver`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized` and contributes to the `sized` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/coinductive-1.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 17 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ revisions: current next; //@ ignore-compare-mode-next-solver (explicit revisions); //@[next] compile-flags: -Znext-solver

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
