# Research: sources/rust/tests/ui/self/dyn-dispatch-do-not-mix-normalized-and-unnormalized.rs

## Purpose
`dyn-dispatch-do-not-mix-normalized-and-unnormalized.rs` is a Rust compiler UI test for dyn compatibility and dispatch receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `TraitB`, trait `TraitC`, type `Value`, trait `TraitD`, type `Scalar`, trait `TraitE`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `trait` `TraitB` declared as `trait TraitB<T> {}`
- line 14: `trait` `TraitC` declared as `trait TraitC: TraitB<Self::Value> {`
- line 15: `type` `Value` declared as `type Value;`
- line 18: `trait` `TraitD` declared as `trait TraitD: TraitC<Value = Self::Scalar> {`
- line 19: `type` `Scalar` declared as `type Scalar;`
- line 22: `trait` `TraitE` declared as `trait TraitE {`
- line 23: `fn` `apply` declared as `fn apply<PF: TraitD<Scalar = i32>>(&self);`
- line 26: `fn` `main` declared as `fn main() {}`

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
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/dyn-dispatch-do-not-mix-normalized-and-unnormalized.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `Self`.

## Test and Build Signals
- Source size: 26 line(s); detected named item count: 8.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Source comments that document intent: line 3: `// Regression test for <https://github.com/rust-lang/rust/issues/138937>.` | line 5: `// Previously, we'd take the normalized param env's clauses which included` | line 6: `// `<PF as TraitC>::Value = i32`, which comes from the supertraits of `TraitD`` | line 7: `// after normalizing `<PF as TraitC>::Value = <PF as TraitD>::Scalar`. Since`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
