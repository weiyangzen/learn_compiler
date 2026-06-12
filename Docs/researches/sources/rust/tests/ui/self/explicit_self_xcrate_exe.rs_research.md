# Research: sources/rust/tests/ui/self/explicit_self_xcrate_exe.rs

## Purpose
`explicit_self_xcrate_exe.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes fn `main`. It is driven by //@ run-pass, //@ aux-build:explicit_self_xcrate.rs, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `fn` `main` declared as `pub fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ aux-build:explicit_self_xcrate.rs`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 9: `let x = Bar { x: "hello".to_string() };`
- line 10: `x.f();`

## Dependencies
- line 5: `extern crate explicit_self_xcrate`
- line 6: `use explicit_self_xcrate::{Foo, Bar}`
- `aux-build` directives make sibling auxiliary crates part of the build contract.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/explicit_self_xcrate_exe.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Dependent tests must compile the auxiliary crate first and link or import it with the crate name expected by the source.

## Risks
- Risk-sensitive constructs visible in the source: `extern`.

## Test and Build Signals
- Source size: 11 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ aux-build:explicit_self_xcrate.rs

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
