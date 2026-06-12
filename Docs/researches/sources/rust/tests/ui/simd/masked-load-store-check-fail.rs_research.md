# Research: sources/rust/tests/ui/simd/masked-load-store-check-fail.rs

## Purpose
`masked-load-store-check-fail.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `Simd`, fn `main`. It is driven by //@ check-fail, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Simd` declared as `struct Simd<T, const N: usize>([T; N]);`
- line 10: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ check-fail`
- line 2: `#![feature(repr_simd, core_intrinsics)]`
- line 6: `#[derive(Copy, Clone)]`
- line 7: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 17: `arr.as_ptr(),`
- line 24: `arr.as_ptr(),`

## Dependencies
- line 4: `use std::intrinsics::simd::{SimdAlign, simd_masked_load, simd_masked_store}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/masked-load-store-check-fail.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 29 line(s); detected named item count: 2.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: //@ check-fail
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #[derive(Copy, Clone)]; #[repr(simd)]
- Representative diagnostics: line 20: `//~^^ ERROR mismatched types` | line 27: `//~^^ ERROR mismatched types`
- Source comments that document intent: line 20: `//~^^ ERROR mismatched types` | line 27: `//~^^ ERROR mismatched types`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
