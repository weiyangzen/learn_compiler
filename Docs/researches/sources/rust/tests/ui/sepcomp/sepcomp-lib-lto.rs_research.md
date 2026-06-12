# Research: sources/rust/tests/ui/sepcomp/sepcomp-lib-lto.rs

## Purpose
`sepcomp-lib-lto.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes fn `main`. It is driven by //@ run-pass, //@ aux-build:sepcomp_lib.rs, //@ compile-flags: -C lto -g, //@ no-prefer-dynamic, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 15: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 5: `//@ aux-build:sepcomp_lib.rs`
- line 6: `//@ compile-flags: -C lto -g`
- line 7: `//@ no-prefer-dynamic`
- line 8: `//@ ignore-backends: gcc`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 16: `assert_eq!(one(), 1);`
- line 17: `assert_eq!(two(), 2);`
- line 18: `assert_eq!(three(), 3);`

## Dependencies
- line 10: `extern crate sepcomp_lib`
- line 11: `use sepcomp_lib::a::one`
- line 12: `use sepcomp_lib::b::two`
- line 13: `use sepcomp_lib::c::three`
- `aux-build` directives make sibling auxiliary crates part of the build contract.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/sepcomp-lib-lto.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Dependent tests must compile the auxiliary crate first and link or import it with the crate name expected by the source.

## Risks
- Risk-sensitive constructs visible in the source: `dyn`, `extern`.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 19 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ aux-build:sepcomp_lib.rs; //@ compile-flags: -C lto -g; //@ no-prefer-dynamic; //@ ignore-backends: gcc
- Source comments that document intent: line 2: `// Check that we can use `-C lto` when linking against libraries that were` | line 3: `// separately compiled.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
