# Research: sources/rust/tests/ui/sepcomp/sepcomp-statics.rs

## Purpose
`sepcomp-statics.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes fn `pad`, const `ONE`, mod `b`, fn `pad`, static `THREE`, mod `a`. It is driven by //@ run-pass, //@ compile-flags: -C codegen-units=3, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `fn` `pad` declared as `fn pad() -> usize { 0 }`
- line 10: `const` `ONE` declared as `const ONE: usize = 1;`
- line 12: `mod` `b` declared as `mod b {`
- line 16: `fn` `pad` declared as `fn pad() -> usize { 0 }`
- line 18: `static` `THREE` declared as `pub static THREE: usize = crate::ONE + crate::a::TWO;`
- line 21: `mod` `a` declared as `mod a {`
- line 22: `fn` `pad` declared as `fn pad() -> usize { 0 }`
- line 24: `const` `TWO` declared as `pub const TWO: usize = crate::ONE + crate::ONE;`
- line 27: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 3: `//@ compile-flags: -C codegen-units=3`
- line 2: `#![allow(dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 28: `assert_eq!(ONE, 1);`
- line 29: `assert_eq!(a::TWO, 2);`
- line 30: `assert_eq!(b::THREE, 3);`

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/sepcomp-statics.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 31 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ compile-flags: -C codegen-units=3
- Attributes/features: #![allow(dead_code)]
- Source comments that document intent: line 5: `// Test references to static items across compilation units.` | line 13: `// Separate compilation always switches to the LLVM module with the fewest` | line 14: `// instructions.  Make sure we have some instructions in this module so` | line 15: `// that `a` and `b` don't go into the same compilation unit.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
