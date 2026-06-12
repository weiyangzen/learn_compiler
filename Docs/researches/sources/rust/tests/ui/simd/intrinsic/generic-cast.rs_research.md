# Research: sources/rust/tests/ui/simd/intrinsic/generic-cast.rs

## Purpose
`generic-cast.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `i32x4`, struct `i32x8`, struct `f32x4`, struct `f32x8`, fn `main`. It is driven by //@ build-fail, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `struct` `i32x4` declared as `struct i32x4([i32; 4]);`
- line 14: `struct` `i32x8` declared as `struct i32x8([i32; 8]);`
- line 19: `struct` `f32x4` declared as `struct f32x4([f32; 4]);`
- line 23: `struct` `f32x8` declared as `struct f32x8([f32; 8]);`
- line 25: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 3: `#![feature(repr_simd, core_intrinsics)]`
- line 7: `#[repr(simd)]`
- line 8: `#[derive(Copy, Clone)]`
- line 9: `#[allow(non_camel_case_types)]`
- line 11: `#[repr(simd)]`
- line 12: `#[derive(Copy, Clone)]`
- line 13: `#[allow(non_camel_case_types)]`
- line 16: `#[repr(simd)]`
- line 17: `#[derive(Copy, Clone)]`
- line 18: `#[allow(non_camel_case_types)]`
- line 20: `#[repr(simd)]`
- line 21: `#[derive(Copy, Clone)]`
- ... 1 additional entries omitted from this compact per-file report

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::intrinsics::simd::simd_cast`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-cast.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 5.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: //@ build-fail
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[allow(non_camel_case_types)]
- Representative diagnostics: line 30: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 32: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 34: `//~^ ERROR expected SIMD return type, found non-SIMD `i32`` | line 36: `//~^ ERROR return type with length 4 (same as input type `i32x4`), found `i32x8` with length 8`
- Source comments that document intent: line 30: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 32: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 34: `//~^ ERROR expected SIMD return type, found non-SIMD `i32`` | line 36: `//~^ ERROR return type with length 4 (same as input type `i32x4`), found `i32x8` with length 8`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
