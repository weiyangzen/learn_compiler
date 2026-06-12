# Research: sources/rust/tests/ui/sepcomp/sepcomp-lib.rs

## Purpose
`sepcomp-lib.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes fn `main`. It is driven by //@ run-pass, //@ aux-build:sepcomp_lib.rs, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ aux-build:sepcomp_lib.rs`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 13: `assert_eq!(one(), 1);`
- line 14: `assert_eq!(two(), 2);`
- line 15: `assert_eq!(three(), 3);`

## Dependencies
- line 7: `extern crate sepcomp_lib`
- line 8: `use sepcomp_lib::a::one`
- line 9: `use sepcomp_lib::b::two`
- line 10: `use sepcomp_lib::c::three`
- `aux-build` directives make sibling auxiliary crates part of the build contract.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/sepcomp-lib.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Dependent tests must compile the auxiliary crate first and link or import it with the crate name expected by the source.

## Risks
- Risk-sensitive constructs visible in the source: `extern`.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 16 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ aux-build:sepcomp_lib.rs
- Source comments that document intent: line 4: `// Test linking against a library built with -C codegen-units > 1`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
