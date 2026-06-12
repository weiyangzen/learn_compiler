# Research: sources/rust/tests/ui/sized/dont-incompletely-prefer-built-in.rs

## Purpose
`dont-incompletely-prefer-built-in.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes struct `W`, fn `is_sized`, fn `dummy`, fn `non_param_where_bound`, fn `main`. It is driven by //@ check-pass, //@ revisions: current next, //@ ignore-compare-mode-next-solver (explicit revisions), //@[next] compile-flags: -Znext-solver, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `struct` `W` declared as `struct W<T: ?Sized>(T);`
- line 8: `fn` `is_sized` declared as `fn is_sized<T: Sized>(x: *const T) {}`
- line 10: `fn` `dummy` declared as `fn dummy<T: ?Sized>() -> *const T { todo!() }`
- line 12: `fn` `non_param_where_bound` declared as `fn non_param_where_bound<T: ?Sized>()`
- line 21: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/dont-incompletely-prefer-built-in.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `Sized`.

## Test and Build Signals
- Source size: 21 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ revisions: current next; //@ ignore-compare-mode-next-solver (explicit revisions); //@[next] compile-flags: -Znext-solver

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
