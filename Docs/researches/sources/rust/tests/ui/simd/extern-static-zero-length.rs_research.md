# Research: sources/rust/tests/ui/simd/extern-static-zero-length.rs

## Purpose
`extern-static-zero-length.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `Simd`, static `VAR`, static `VAR2`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `Simd` declared as `struct Simd<T, const N: usize>([T; N]);`
- line 7: `static` `VAR` declared as `static VAR: Simd<u8, 0>;`
- line 9: `static` `VAR2` declared as `static VAR2: Simd<u8, 1_000_000>;`
- line 13: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `#![feature(repr_simd)]`
- line 3: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/extern-static-zero-length.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `extern`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 13 line(s); detected named item count: 4.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(repr_simd)]; #[repr(simd)]
- Representative diagnostics: line 8: `//~^ ERROR the SIMD type `Simd<u8, 0>` has zero elements` | line 10: `//~^ ERROR the SIMD type `Simd<u8, 1000000>` has more elements than the limit 32768`
- Source comments that document intent: line 8: `//~^ ERROR the SIMD type `Simd<u8, 0>` has zero elements` | line 10: `//~^ ERROR the SIMD type `Simd<u8, 1000000>` has more elements than the limit 32768`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
