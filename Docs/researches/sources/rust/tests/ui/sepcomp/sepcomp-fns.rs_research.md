# Research: sources/rust/tests/ui/sepcomp/sepcomp-fns.rs

## Purpose
`sepcomp-fns.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes fn `one`, mod `a`, fn `two`, mod `b`, fn `three`, fn `main`. It is driven by //@ run-pass, //@ compile-flags: -C codegen-units=3, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `fn` `one` declared as `fn one() -> usize { 1 }`
- line 14: `mod` `a` declared as `mod a {`
- line 15: `fn` `two` declared as `pub fn two() -> usize {`
- line 20: `mod` `b` declared as `mod b {`
- line 21: `fn` `three` declared as `pub fn three() -> usize {`
- line 26: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ compile-flags: -C codegen-units=3`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 27: `assert_eq!(one(), 1);`
- line 28: `assert_eq!(a::two(), 2);`
- line 29: `assert_eq!(b::three(), 3);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/sepcomp-fns.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 30 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ compile-flags: -C codegen-units=3
- Source comments that document intent: line 4: `// Test basic separate compilation functionality.  The functions should be able` | line 5: `// to call each other even though they will be placed in different compilation` | line 6: `// units.` | line 8: `// Generate some code in the first compilation unit before declaring any`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
