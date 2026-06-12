# Research: sources/rust/tests/ui/simd/simd-lane-limit-err-npow2.rs

## Purpose
`simd-lane-limit-err-npow2.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `main`. It is driven by //@ build-fail, //@ aux-crate:simd=simd-lane-limit.rs, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ aux-crate:simd=simd-lane-limit.rs`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 4: `extern crate simd`
- line 6: `use simd::Simd`
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/simd-lane-limit-err-npow2.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `extern`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 12 line(s); detected named item count: 1.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ build-fail; //@ aux-crate:simd=simd-lane-limit.rs
- Representative diagnostics: line 11: `//~^ ERROR the SIMD type `simd::Simd<i32, 24>` has more elements than the limit 8`
- Source comments that document intent: line 9: `// test non-power-of-two, since #[repr(simd, packed)] has unusual layout` | line 11: `//~^ ERROR the SIMD type `simd::Simd<i32, 24>` has more elements than the limit 8`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
