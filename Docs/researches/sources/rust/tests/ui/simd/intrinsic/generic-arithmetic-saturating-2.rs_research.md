# Research: sources/rust/tests/ui/simd/intrinsic/generic-arithmetic-saturating-2.rs

## Purpose
`generic-arithmetic-saturating-2.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `i32x4`, struct `x4`, struct `f32x4`, fn `main`. It is driven by //@ build-fail, //@ ignore-emscripten, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `struct` `i32x4` declared as `pub struct i32x4(pub [i32; 4]);`
- line 14: `struct` `x4` declared as `pub struct x4<T>(pub [T; 4]);`
- line 18: `struct` `f32x4` declared as `pub struct f32x4(pub [f32; 4]);`
- line 20: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ ignore-emscripten`
- line 3: `#![feature(repr_simd, core_intrinsics)]`
- line 4: `#![allow(non_camel_case_types)]`
- line 8: `#[repr(simd)]`
- line 9: `#[derive(Copy, Clone)]`
- line 12: `#[repr(simd)]`
- line 13: `#[derive(Copy, Clone)]`
- line 16: `#[repr(simd)]`
- line 17: `#[derive(Copy, Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::intrinsics::simd::{simd_saturating_add, simd_saturating_sub}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-arithmetic-saturating-2.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 36 line(s); detected named item count: 4.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: //@ build-fail; //@ ignore-emscripten
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]
- Representative diagnostics: line 32: `//~^ ERROR expected element type `f32` of vector type `f32x4` to be a signed or unsigned integer type` | line 34: `//~^ ERROR expected element type `f32` of vector type `f32x4` to be a signed or unsigned integer type`
- Source comments that document intent: line 32: `//~^ ERROR expected element type `f32` of vector type `f32x4` to be a signed or unsigned integer type` | line 34: `//~^ ERROR expected element type `f32` of vector type `f32x4` to be a signed or unsigned integer type`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
