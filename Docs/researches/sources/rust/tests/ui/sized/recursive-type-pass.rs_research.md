# Research: sources/rust/tests/ui/sized/recursive-type-pass.rs

## Purpose
`recursive-type-pass.rs` is a Rust compiler UI test for sizedness, unsized, and recursive type validation. Rust UI coverage for `Sized` obligations, recursive type size analysis, unsized locals/returns, coinductive reasoning, and inference edge cases. Its visible test surface includes trait `A`, impl `A for ()`, type `Assoc`, struct `Foo`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 2: `trait` `A` declared as `trait A { type Assoc; }`
- line 4: `impl` `A for ()` declared as `impl A for () {`
- line 6: `type` `Assoc` declared as `type Assoc = Foo<()>;`
- line 8: `struct` `Foo` declared as `struct Foo<T: A>(T::Assoc);`
- line 10: `fn` `main` declared as `fn main() {}`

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
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized/recursive-type-pass.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 10 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Source comments that document intent: line 5: `// FIXME: it would be nice for this to at least cause a warning.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
