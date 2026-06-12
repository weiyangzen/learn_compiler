# Research: sources/rust/tests/ui/sepcomp/auxiliary/sepcomp-extern-lib.rs

## Purpose
`sepcomp-extern-lib.rs` is a Rust compiler UI test for separate compilation/linkage validation. Rust UI coverage for separate compilation and crate linkage behavior across auxiliary crates, extern crates, statics, functions, LTO, and unwind paths. Its visible test surface includes fn `foo`. It is driven by default compiletest behavior, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 2: `fn` `foo` declared as `pub extern "C" fn foo() -> usize {`

Directive and attribute surface:
- line 1: `#[no_mangle]`

## Control Flow
This auxiliary crate is declaration-centered. Compiletest builds it before a dependent UI test, so the important flow is crate compilation, metadata emission, and later cross-crate lookup rather than standalone execution.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/sepcomp/auxiliary` and contributes to the `sepcomp` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sepcomp/auxiliary/sepcomp-extern-lib.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- As an auxiliary file, it is consumed by another listed or adjacent UI test rather than serving only as a standalone test entry.

## Risks
- Risk-sensitive constructs visible in the source: `extern`.
- Separate-compilation tests can fail from metadata, linker, crate-type, or optimization pipeline changes.

## Test and Build Signals
- Source size: 4 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #[no_mangle]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
