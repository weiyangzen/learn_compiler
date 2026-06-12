# Research: sources/rust/tests/ui/simd/repr_packed.rs

## Purpose
`repr_packed.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, fn `check_size_align`, fn `check_ty`, fn `main`. It is driven by //@ ignore-backends: gcc, //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `mod` `minisimd` declared as `mod minisimd;`
- line 13: `fn` `check_size_align` declared as `fn check_size_align<T, const N: usize>() {`
- line 19: `fn` `check_ty` declared as `fn check_ty<T>() {`
- line 29: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ ignore-backends: gcc`
- line 2: `//@ run-pass`
- line 4: `#![feature(repr_simd, core_intrinsics)]`
- line 5: `#![allow(non_camel_case_types)]`
- line 7: `#[path = "../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 15: `assert_eq!(mem::size_of::<PackedSimd<T, N>>(), mem::size_of::<[T; N]>());`
- line 16: `assert_eq!(mem::size_of::<PackedSimd<T, N>>() % mem::align_of::<PackedSimd<T, N>>(), 0);`
- line 45: `assert_eq!(x.into_array(), [2., 3., 4., 5.]);`
- line 54: `let arr: [f64; 3] = x.into_array();`
- line 55: `assert_eq!(arr, [2., 3., 4.]);`

## Dependencies
- line 9: `use minisimd::*`
- line 11: `use std::intrinsics::simd::simd_add`
- line 14: `use std::mem`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/repr_packed.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `repr(packed)`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 57 line(s); detected named item count: 4.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ ignore-backends: gcc; //@ run-pass
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(non_camel_case_types)]; #[path = "../../auxiliary/minisimd.rs"]
- Source comments that document intent: line 39: `// powers-of-two have no padding and have the same layout as #[repr(simd)]` | line 47: `// non-powers-of-two should have padding (which is removed by #[repr(packed)]),` | line 48: `// but the intrinsic handles it`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
