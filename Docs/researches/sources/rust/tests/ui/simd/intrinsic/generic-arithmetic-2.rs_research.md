# Research: sources/rust/tests/ui/simd/intrinsic/generic-arithmetic-2.rs

## Purpose
`generic-arithmetic-2.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `i32x4`, struct `u32x4`, struct `f32x4`, fn `main`. It is driven by //@ build-fail, //@ ignore-backends: gcc, and its inline markers indicate a compile-fail or diagnostic-shape signal with 28 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `struct` `i32x4` declared as `pub struct i32x4(pub [i32; 4]);`
- line 15: `struct` `u32x4` declared as `pub struct u32x4(pub [u32; 4]);`
- line 19: `struct` `f32x4` declared as `pub struct f32x4(pub [f32; 4]);`
- line 21: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ ignore-backends: gcc`
- line 4: `#![feature(repr_simd, core_intrinsics)]`
- line 5: `#![allow(non_camel_case_types)]`
- line 9: `#[repr(simd)]`
- line 10: `#[derive(Copy, Clone)]`
- line 13: `#[repr(simd)]`
- line 14: `#[derive(Copy, Clone)]`
- line 17: `#[repr(simd)]`
- line 18: `#[derive(Copy, Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 7: `use std::intrinsics::simd::*`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-arithmetic-2.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 128 line(s); detected named item count: 4.
- Inline diagnostic expectations: 28 marker(s).
- Compiletest directives: //@ build-fail; //@ ignore-backends: gcc
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]
- Representative diagnostics: line 70: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 72: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 74: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 76: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 78: `//~^ ERROR expected SIMD input type, found non-SIMD `i32``
- Source comments that document intent: line 70: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 72: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 74: `//~^ ERROR expected SIMD input type, found non-SIMD `i32`` | line 76: `//~^ ERROR expected SIMD input type, found non-SIMD `i32``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
