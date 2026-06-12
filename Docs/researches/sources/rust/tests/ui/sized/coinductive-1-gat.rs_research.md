# Research: sources/rust/tests/ui/sized/coinductive-1-gat.rs

## Purpose
`coinductive-1-gat.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes struct `Node`, trait `Trait`, type `Assoc`, impl `Trait for Vec<()>`, type `Assoc`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 2: `struct` `Node` declared as `struct Node<C: Trait>(C::Assoc::<Self>);`
- line 4: `trait` `Trait` declared as `trait Trait {`
- line 5: `type` `Assoc` declared as `type Assoc<T>;`
- line 8: `impl` `Trait for Vec<()>` declared as `impl Trait for Vec<()> {`
- line 9: `type` `Assoc` declared as `type Assoc<T> = Vec<T>;`
- line 12: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ check-pass`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized` and contributes to the `sized` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/coinductive-1-gat.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 14 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
