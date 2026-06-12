# Research: sources/rust/tests/ui/simd/issue-85915-simd-ptrs.rs

## Purpose
`issue-85915-simd-ptrs.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, type `cptrx4`, type `mptrx4`, fn `main`. It is driven by //@ run-pass, //@ ignore-emscripten, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 10: `mod` `minisimd` declared as `mod minisimd;`
- line 15: `type` `cptrx4` declared as `type cptrx4<T> = Simd<*const T, 4>;`
- line 17: `type` `mptrx4` declared as `type mptrx4<T> = Simd<*mut T, 4>;`
- line 19: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ ignore-emscripten`
- line 6: `#![feature(repr_simd, core_intrinsics)]`
- line 7: `#![allow(non_camel_case_types)]`
- line 9: `#[path = "../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 30: `pointer.offset(0) as *const f32,`
- line 31: `pointer.offset(2),`
- line 32: `pointer.offset(4),`
- line 33: `pointer.offset(6),`
- line 38: `assert_eq!(r_strided, s_strided);`
- line 45: `pointer.offset(0) as *mut f32,`
- line 46: `pointer.offset(2),`
- line 47: `pointer.offset(4),`
- line 48: `pointer.offset(6),`
- line 54: `assert_eq!(x, [42., 1., 43., 3., 4., 5., 45., 7.]);`

## Dependencies
- line 11: `use minisimd::*`
- line 13: `use std::intrinsics::simd::{simd_gather, simd_scatter}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/issue-85915-simd-ptrs.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 56 line(s); detected named item count: 4.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ ignore-emscripten
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(non_camel_case_types)]; #[path = "../../auxiliary/minisimd.rs"]
- Source comments that document intent: line 4: `// Short form of the generic gather/scatter tests,` | line 5: `// verifying simd([*const T; N]) and simd([*mut T; N]) pass typeck and work.` | line 26: `// reading from *const` | line 41: `// writing to *mut`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
