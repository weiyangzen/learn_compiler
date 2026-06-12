# Research: sources/rust/tests/ui/simd/not-out-of-bounds.rs

## Purpose
`not-out-of-bounds.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `u8x2`, struct `u8x4`, struct `u8x8`, struct `u8x16`, struct `u8x32`, struct `u8x64`. It is driven by //@ build-fail, //@ ignore-backends: gcc, and its inline markers indicate a compile-fail or diagnostic-shape signal with 9 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `struct` `u8x2` declared as `struct u8x2([u8; 2]);`
- line 14: `struct` `u8x4` declared as `struct u8x4([u8; 4]);`
- line 18: `struct` `u8x8` declared as `struct u8x8([u8; 8]);`
- line 22: `struct` `u8x16` declared as `struct u8x16([u8; 16]);`
- line 26: `struct` `u8x32` declared as `struct u8x32([u8; 32]);`
- line 30: `struct` `u8x64` declared as `struct u8x64([u8; 64]);`
- line 35: `struct` `SimdShuffleIdx` declared as `struct SimdShuffleIdx<const LEN: usize>([u32; LEN]);`
- line 40: `macro_rules` `test_shuffle_lanes` declared as `macro_rules! test_shuffle_lanes {`
- line 44: `const` `IDX` declared as `const IDX: SimdShuffleIdx<$n> = SimdShuffleIdx({`
- line 67: `fn` `main` declared as `fn main() {`
- line 76: `const` `I` declared as `const I: SimdShuffleIdx<2> = SimdShuffleIdx([4, 4]);`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ ignore-backends: gcc`
- line 3: `#![allow(non_camel_case_types)]`
- line 4: `#![feature(repr_simd, core_intrinsics)]`
- line 8: `#[repr(simd)]`
- line 9: `#[derive(Copy, Clone)]`
- line 12: `#[repr(simd)]`
- line 13: `#[derive(Copy, Clone)]`
- line 16: `#[repr(simd)]`
- line 17: `#[derive(Copy, Clone)]`
- line 20: `#[repr(simd)]`
- line 21: `#[derive(Copy, Clone)]`
- line 24: `#[repr(simd)]`
- line 25: `#[derive(Copy, Clone)]`
- ... 3 additional entries omitted from this compact per-file report

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 50: `let vals = [0; $n].map(|_| { n = n - 1; n });`

## Dependencies
- line 32: `use std::intrinsics::simd::*`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/not-out-of-bounds.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 87 line(s); detected named item count: 11.
- Inline diagnostic expectations: 9 marker(s).
- Compiletest directives: //@ build-fail; //@ ignore-backends: gcc
- Attributes/features: #![allow(non_camel_case_types)]; #![feature(repr_simd, core_intrinsics)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]; #[repr(simd)]; #[derive(Copy, Clone)]
- Representative diagnostics: line 58: `//~^^^^^ ERROR: invalid monomorphization of `simd_shuffle` intrinsic: SIMD index #0 is out of bounds` | line 59: `//~| ERROR: invalid monomorphization of `simd_shuffle` intrinsic: SIMD index #0 is out of bounds` | line 60: `//~| ERROR: invalid monomorphization of `simd_shuffle` intrinsic: SIMD index #0 is out of bounds` | line 61: `//~| ERROR: invalid monomorphization of `simd_shuffle` intrinsic: SIMD index #0 is out of bounds` | line 62: `//~| ERROR: invalid monomorphization of `simd_shuffle` intrinsic: SIMD index #0 is out of bounds`
- Source comments that document intent: line 6: `// Test for #73542 to verify out-of-bounds shuffle vectors do not compile.` | line 37: `// Test vectors by lane size. Since LLVM does not distinguish between a shuffle` | line 38: `// over two f32s and a shuffle over two u64s, or any other such combination,` | line 39: `// it is not necessary to test every possible vector, only lane counts.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
