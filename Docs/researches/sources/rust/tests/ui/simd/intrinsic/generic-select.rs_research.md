# Research: sources/rust/tests/ui/simd/intrinsic/generic-select.rs

## Purpose
`generic-select.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `f32x4`, struct `u32x4`, struct `b8x4`, struct `b8x8`, fn `main`. It is driven by //@ build-fail, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 13: `struct` `f32x4` declared as `pub struct f32x4(pub [f32; 4]);`
- line 17: `struct` `u32x4` declared as `pub struct u32x4(pub [u32; 4]);`
- line 21: `struct` `b8x4` declared as `struct b8x4(pub [i8; 4]);`
- line 25: `struct` `b8x8` declared as `struct b8x8(pub [i8; 8]);`
- line 27: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 6: `#![feature(repr_simd, core_intrinsics)]`
- line 7: `#![allow(non_camel_case_types)]`
- line 11: `#[repr(simd)]`
- line 12: `#[derive(Copy, Clone)]`
- line 15: `#[repr(simd)]`
- line 16: `#[derive(Copy, Clone)]`
- line 19: `#[repr(simd)]`
- line 20: `#[derive(Copy, Clone, PartialEq)]`
- line 23: `#[repr(simd)]`
- line 24: `#[derive(Copy, Clone, PartialEq)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 9: `use std::intrinsics::simd::{simd_select, simd_select_bitmask}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-select.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 57 line(s); detected named item count: 5.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: //@ build-fail
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone, PartialEq)]; #[repr(simd)]; #[derive(Copy, Clone, PartialEq)]
- Representative diagnostics: line 37: `//~^ ERROR mismatched lengths: mask length `8` != other vector length `4`` | line 40: `//~^ ERROR expected mask element type to be an integer, found `f32`` | line 43: `//~^ ERROR found non-SIMD `u32`` | line 46: `//~^ ERROR invalid bitmask `u16`, expected `u8` or `[u8; 1]`` | line 49: `//~^ ERROR found non-SIMD `u32``
- Source comments that document intent: line 3: `// Test that the simd_select intrinsic produces ok-ish error` | line 4: `// messages when misused.` | line 37: `//~^ ERROR mismatched lengths: mask length `8` != other vector length `4`` | line 40: `//~^ ERROR expected mask element type to be an integer, found `f32``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
