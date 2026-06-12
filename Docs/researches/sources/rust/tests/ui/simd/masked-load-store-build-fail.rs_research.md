# Research: sources/rust/tests/ui/simd/masked-load-store-build-fail.rs

## Purpose
`masked-load-store-build-fail.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `Simd`, fn `main`. It is driven by //@ build-fail, //@ ignore-backends: gcc, and its inline markers indicate a compile-fail or diagnostic-shape signal with 8 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `struct` `Simd` declared as `struct Simd<T, const N: usize>([T; N]);`
- line 11: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ ignore-backends: gcc`
- line 3: `#![feature(repr_simd, core_intrinsics)]`
- line 7: `#[derive(Copy, Clone)]`
- line 8: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 19: `arr.as_ptr(),`
- line 26: `arr.as_ptr() as *const i8,`
- line 33: `arr.as_ptr(),`
- line 40: `arr.as_ptr(),`
- line 47: `arr.as_ptr(),`
- line 54: `arr.as_ptr(),`
- line 61: `arr.as_mut_ptr(),`
- line 68: `arr.as_mut_ptr(),`

## Dependencies
- line 5: `use std::intrinsics::simd::{SimdAlign, simd_masked_load, simd_masked_store}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/masked-load-store-build-fail.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 72 line(s); detected named item count: 2.
- Inline diagnostic expectations: 8 marker(s).
- Compiletest directives: //@ build-fail; //@ ignore-backends: gcc
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #[derive(Copy, Clone)]; #[repr(simd)]
- Representative diagnostics: line 16: `//~v ERROR expected third argument with length 8 (same as input type `Simd<i8, 8>`), found `Simd<u8, 4>` with length 4` | line 23: `//~v ERROR expected element type `u8` of second argument `*const i8` to be a pointer to the element type `u8` of the first argument `Simd<u8, 4>`, found `u8` != `*_ u8`` | line 30: `//~v ERROR expected element type `u32` of second argument `*const u8` to be a pointer to the element type `u32` of the first argument `Simd<u32, 4>`, found `u32` != `*_ u32`` | line 37: `//~v ERROR expected mask element type to be an integer, found `f32`` | line 44: `//~v ERROR expected element type `u32` of second argument `*const u8` to be a pointer to the element type `u32` of the first argument `Simd<u32, 4>`, found `u32` != `*mut u32``
- Source comments that document intent: line 16: `//~v ERROR expected third argument with length 8 (same as input type `Simd<i8, 8>`), found `Simd<u8, 4>` with length 4` | line 23: `//~v ERROR expected element type `u8` of second argument `*const i8` to be a pointer to the element type `u8` of the first argument `Simd<u8, 4>`, found `u8` != `*_ u8`` | line 30: `//~v ERROR expected element type `u32` of second argument `*const u8` to be a pointer to the element type `u32` of the first argument `Simd<u32, 4>`, found `u32` != `*_ u32`` | line 37: `//~v ERROR expected mask element type to be an integer, found `f32``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
