# Research: sources/rust/tests/ui/sepcomp/sepcomp-cci.rs

## Purpose
`sepcomp-cci.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes fn `call1`, mod `a`, fn `call2`, mod `b`, fn `call3`, fn `main`. It is driven by //@ run-pass, //@ compile-flags: -C codegen-units=3, //@ aux-build:sepcomp_cci_lib.rs, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `fn` `call1` declared as `fn call1() -> usize {`
- line 15: `mod` `a` declared as `mod a {`
- line 17: `fn` `call2` declared as `pub fn call2() -> usize {`
- line 22: `mod` `b` declared as `mod b {`
- line 24: `fn` `call3` declared as `pub fn call3() -> usize {`
- line 29: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ compile-flags: -C codegen-units=3`
- line 3: `//@ aux-build:sepcomp_cci_lib.rs`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 30: `assert_eq!(call1(), 1234);`
- line 31: `assert_eq!(a::call2(), 1234);`
- line 32: `assert_eq!(b::call3(), 1234);`

## Dependencies
- line 8: `extern crate sepcomp_cci_lib`
- line 9: `use sepcomp_cci_lib::{cci_fn, CCI_CONST}`
- line 16: `use sepcomp_cci_lib::{cci_fn, CCI_CONST}`
- line 23: `use sepcomp_cci_lib::{cci_fn, CCI_CONST}`
- `aux-build` directives make sibling auxiliary crates part of the build contract.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/sepcomp-cci.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Dependent tests must compile the auxiliary crate first and link or import it with the crate name expected by the source.

## Risks
- Risk-sensitive constructs visible in the source: `extern`.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 33 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ compile-flags: -C codegen-units=3; //@ aux-build:sepcomp_cci_lib.rs
- Source comments that document intent: line 5: `// Test accessing cross-crate inlined items from multiple compilation units.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
