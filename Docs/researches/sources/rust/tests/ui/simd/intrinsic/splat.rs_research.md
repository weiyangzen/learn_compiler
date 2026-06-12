# Research: sources/rust/tests/ui/simd/intrinsic/splat.rs

## Purpose
`splat.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, fn `main`, static `ZERO`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `mod` `minisimd` declared as `mod minisimd;`
- line 10: `fn` `main` declared as `fn main() {`
- line 42: `static` `ZERO` declared as `static ZERO: u8 = 0u8;`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![feature(repr_simd, core_intrinsics)]`
- line 4: `#[path = "../../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 14: `assert_eq!(x.into_array(), [123; 1]);`
- line 15: `assert_eq!(x.into_array(), y.into_array());`
- line 19: `assert_eq!(x.into_array(), [42; 2]);`
- line 20: `assert_eq!(x.into_array(), y.into_array());`
- line 24: `assert_eq!(x.into_array(), [42; 4]);`
- line 25: `assert_eq!(x.into_array(), y.into_array());`
- line 29: `assert_eq!(x.into_array(), [-7; 4]);`
- line 30: `assert_eq!(x.into_array(), y.into_array());`
- line 34: `assert_eq!(x.into_array(), [42.0; 4]);`
- line 35: `assert_eq!(x.into_array(), y.into_array());`
- line 39: `assert_eq!(x.into_array(), [42.0; 2]);`
- line 40: `assert_eq!(x.into_array(), y.into_array());`
- line 45: `assert_eq!(x.into_array(), [&raw const ZERO; 2]);`
- line 46: `assert_eq!(x.into_array(), y.into_array());`

## Dependencies
- line 6: `use minisimd::*`
- line 8: `use std::intrinsics::simd::simd_splat`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/splat.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 48 line(s); detected named item count: 3.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #[path = "../../../auxiliary/minisimd.rs"]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
