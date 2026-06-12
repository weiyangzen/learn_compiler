# Research: sources/rust/tests/ui/sepcomp/auxiliary/sepcomp_lib.rs

## Purpose
`sepcomp_lib.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes mod `a`, fn `one`, mod `b`, fn `two`, mod `c`, fn `three`. It is driven by //@ compile-flags: -C codegen-units=3 --crate-type=rlib,dylib -g, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 3: `mod` `a` declared as `pub mod a {`
- line 4: `fn` `one` declared as `pub fn one() -> usize {`
- line 9: `mod` `b` declared as `pub mod b {`
- line 10: `fn` `two` declared as `pub fn two() -> usize {`
- line 15: `mod` `c` declared as `pub mod c {`
- line 18: `fn` `three` declared as `pub fn three() -> usize {`

Directive and attribute surface:
- line 1: `//@ compile-flags: -C codegen-units=3 --crate-type=rlib,dylib -g`

## Control Flow
This auxiliary crate is declaration-centered. Compiletest builds it before a dependent UI test, so the important flow is crate compilation, metadata emission, and later cross-crate lookup rather than standalone execution.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 16: `use crate::a::one`
- line 17: `use crate::b::two`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp/auxiliary` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/auxiliary/sepcomp_lib.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- As an auxiliary file, it is consumed by another listed or adjacent UI test rather than serving only as a standalone test entry.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 21 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ compile-flags: -C codegen-units=3 --crate-type=rlib,dylib -g

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
