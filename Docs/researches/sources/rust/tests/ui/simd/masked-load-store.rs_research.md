# Research: sources/rust/tests/ui/simd/masked-load-store.rs

## Purpose
`masked-load-store.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, const `fn`, fn `main`. It is driven by //@ ignore-backends: gcc, //@ compile-flags: --cfg minisimd_const, //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `mod` `minisimd` declared as `mod minisimd;`
- line 12: `const` `fn` declared as `const fn masked_load_store() {`
- line 42: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ ignore-backends: gcc`
- line 2: `//@ compile-flags: --cfg minisimd_const`
- line 3: `//@ run-pass`
- line 4: `#![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]`
- line 6: `#[path = "../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 19: `b_src.as_ptr(),`
- line 23: `assert_eq!(b.as_array(), &[4, 9, 6, 7]);`
- line 29: `output.as_mut_ptr(),`
- line 32: `assert_eq!(&output, &[0, 1, 2, u8::MAX, u8::MAX]);`
- line 35: `output[1..].as_mut_ptr(),`
- line 38: `assert_eq!(&output, &[0, 1, 9, 6, u8::MAX]);`

## Dependencies
- line 8: `use minisimd::*`
- line 10: `use std::intrinsics::simd::{SimdAlign, simd_masked_load, simd_masked_store}`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/masked-load-store.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 45 line(s); detected named item count: 3.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ ignore-backends: gcc; //@ compile-flags: --cfg minisimd_const; //@ run-pass
- Attributes/features: #![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]; #[path = "../../auxiliary/minisimd.rs"]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
