# Research: sources/rust/tests/ui/simd/intrinsic/generic-elements.rs

## Purpose
`generic-elements.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `simd_shuffle_const_generic`, struct `i32x2`, struct `i32x4`, struct `i32x8`, struct `f32x2`, struct `f32x4`. It is driven by //@ build-fail, //@ ignore-backends: gcc, and its inline markers indicate a compile-fail or diagnostic-shape signal with 21 diagnostic expectation(s).

## Important APIs and Data Structures
- line 17: `fn` `simd_shuffle_const_generic` declared as `unsafe fn simd_shuffle_const_generic<T, U, const IDX: &'static [u32]>(x: T, y: T) -> U;`
- line 22: `struct` `i32x2` declared as `struct i32x2([i32; 2]);`
- line 26: `struct` `i32x4` declared as `struct i32x4([i32; 4]);`
- line 30: `struct` `i32x8` declared as `struct i32x8([i32; 8]);`
- line 35: `struct` `f32x2` declared as `struct f32x2([f32; 2]);`
- line 39: `struct` `f32x4` declared as `struct f32x4([f32; 4]);`
- line 43: `struct` `f32x8` declared as `struct f32x8([f32; 8]);`
- line 46: `struct` `SimdShuffleIdx` declared as `struct SimdShuffleIdx<const LEN: usize>([u32; LEN]);`
- line 48: `fn` `main` declared as `fn main() {`
- line 59: `const` `IDX2` declared as `const IDX2: SimdShuffleIdx<2> = SimdShuffleIdx([0; 2]);`
- line 62: `const` `IDX4` declared as `const IDX4: SimdShuffleIdx<4> = SimdShuffleIdx([0; 4]);`
- line 65: `const` `IDX8` declared as `const IDX8: SimdShuffleIdx<8> = SimdShuffleIdx([0; 8]);`
- line 83: `const` `I2` declared as `const I2: &[u32] = &[0; 2];`
- line 86: `const` `I4` declared as `const I4: &[u32] = &[0; 4];`
- line 89: `const` `I8` declared as `const I8: &[u32] = &[0; 8];`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ ignore-backends: gcc`
- line 4: `#![feature(`
- line 12: `#![allow(incomplete_features)]`
- line 16: `#[rustc_intrinsic]`
- line 19: `#[repr(simd)]`
- line 20: `#[derive(Copy, Clone)]`
- line 21: `#[allow(non_camel_case_types)]`
- line 23: `#[repr(simd)]`
- line 24: `#[derive(Copy, Clone)]`
- line 25: `#[allow(non_camel_case_types)]`
- line 27: `#[repr(simd)]`
- line 28: `#[derive(Copy, Clone)]`
- line 29: `#[allow(non_camel_case_types)]`
- ... 10 additional entries omitted from this compact per-file report

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 14: `use std::intrinsics::simd::{simd_extract, simd_insert, simd_shuffle}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-elements.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 107 line(s); detected named item count: 15.
- Inline diagnostic expectations: 21 marker(s).
- Compiletest directives: //@ build-fail; //@ ignore-backends: gcc
- Attributes/features: #![feature(; #![allow(incomplete_features)]; #[rustc_intrinsic]; #[repr(simd)]; #[derive(Copy, Clone)]; #[allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[allow(non_camel_case_types)]; #[repr(simd)]
- Representative diagnostics: line 53: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 55: `//~^ ERROR expected inserted type `i32` (element of input `i32x4`), found `f64`` | line 57: `//~^ ERROR expected return type `i32` (element of input `i32x4`), found `f32`` | line 61: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 64: `//~^ ERROR expected SIMD input type, found non-SIMD `i32``
- Source comments that document intent: line 53: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 55: `//~^ ERROR expected inserted type `i32` (element of input `i32x4`), found `f64`` | line 57: `//~^ ERROR expected return type `i32` (element of input `i32x4`), found `f32`` | line 61: `//~^ ERROR expected SIMD input type, found non-SIMD `i32``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
