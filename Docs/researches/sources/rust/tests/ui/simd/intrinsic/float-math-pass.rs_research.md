# Research: sources/rust/tests/ui/simd/intrinsic/float-math-pass.rs

## Purpose
`float-math-pass.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, macro_rules `assert_approx_eq_f32`, macro_rules `assert_approx_eq`, const `fn`, fn `special_math`, fn `main`. It is driven by //@ run-pass, //@ ignore-emscripten, //@ ignore-android, //@ compile-flags: --cfg minisimd_const, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 16: `mod` `minisimd` declared as `mod minisimd;`
- line 21: `macro_rules` `assert_approx_eq_f32` declared as `macro_rules! assert_approx_eq_f32 {`
- line 30: `macro_rules` `assert_approx_eq` declared as `macro_rules! assert_approx_eq {`
- line 41: `const` `fn` declared as `const fn simple_math() {`
- line 76: `fn` `special_math` declared as `fn special_math() {`
- line 107: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ ignore-emscripten`
- line 3: `//@ ignore-android`
- line 4: `//@ compile-flags: --cfg minisimd_const`
- line 12: `#![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]`
- line 13: `#![allow(non_camel_case_types)]`
- line 15: `#[path = "../../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 24: `assert!(`
- line 25: `(*a - *b).abs() < 1.0e-6,`
- line 50: `assert_eq!(x, r);`
- line 54: `assert_eq!(z, r);`
- line 57: `assert_eq!(x, r);`
- line 60: `assert_eq!(x, r);`
- line 63: `assert_eq!(z, r);`
- line 66: `assert_eq!(z, r);`

## Dependencies
- line 17: `use minisimd::*`
- line 19: `use std::intrinsics::simd::*`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/float-math-pass.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 111 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ ignore-emscripten; //@ ignore-android; //@ compile-flags: --cfg minisimd_const
- Attributes/features: #![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]; #![allow(non_camel_case_types)]; #[path = "../../../auxiliary/minisimd.rs"]
- Source comments that document intent: line 6: `// FIXME: this test fails on arm-android because the NDK version 14 is too old.` | line 7: `// It needs at least version 18. We disable it on all android build bots because` | line 8: `// there is no way in compile-test to disable it for an (arch,os) pair.` | line 10: `// Test that the simd floating-point math intrinsics produce correct results.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
