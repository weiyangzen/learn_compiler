# Research: sources/rust/tests/ui/single-use-lifetime/two-uses-in-fn-arguments.rs

## Purpose
`two-uses-in-fn-arguments.rs` is a Rust compiler UI test for single-use lifetime lint validation. Rust UI coverage for the single-use lifetime lint across functions, impls, traits, derives, impl Trait, and lifetime-use counting. Its visible test surface includes fn `c`, fn `d`, fn `main`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `fn` `c` declared as `fn c<'a>(x: &'a u32, y: &'a u32) {}`
- line 14: `fn` `d` declared as `fn d<'a>(x: (&'a u32, &'a u32)) {}`
- line 16: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 4: `//@ check-pass`
- line 6: `#![deny(single_use_lifetimes)]`
- line 7: `#![allow(dead_code)]`
- line 8: `#![allow(unused_variables)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/single-use-lifetime` and contributes to the `single-use-lifetime` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/single-use-lifetime/two-uses-in-fn-arguments.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 3.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![deny(single_use_lifetimes)]; #![allow(dead_code)]; #![allow(unused_variables)]
- Source comments that document intent: line 1: `// Test that we DO NOT warn when lifetime name is used multiple` | line 2: `// arguments, or more than once in a single argument.` | line 10: `// OK: used twice` | line 13: `// OK: used twice`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
