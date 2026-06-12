# Research: sources/rust/tests/ui/simd/simd-bitmask.rs

## Purpose
`simd-bitmask.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, const `fn`, fn `main`. It is driven by //@run-pass, //@ compile-flags: --cfg minisimd_const, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 6: `mod` `minisimd` declared as `mod minisimd;`
- line 11: `const` `fn` declared as `const fn bitmask() {`
- line 73: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@run-pass`
- line 2: `//@ compile-flags: --cfg minisimd_const`
- line 3: `#![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]`
- line 5: `#[path = "../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 18: `assert_eq!(i, 0b0101);`
- line 19: `assert_eq!(a, [0b0101]);`
- line 21: `assert_eq!(i, 0b1010);`
- line 22: `assert_eq!(a, [0b1010]);`
- line 30: `assert_eq!(i, 0b0101000000001100);`
- line 31: `assert_eq!(a, [0b00001100, 0b01010000]);`
- line 33: `assert_eq!(i, 0b0011000000001010);`
- line 34: `assert_eq!(a, [0b00110000, 0b00001010]);`
- line 45: `assert_eq!(r.into_array(), e);`
- line 49: `assert_eq!(r.into_array(), e);`
- line 61: `assert_eq!(r.into_array(), e);`
- line 69: `assert_eq!(r.into_array(), e);`

## Dependencies
- line 7: `use minisimd::*`
- line 9: `use std::intrinsics::simd::{simd_bitmask, simd_select_bitmask}`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/simd-bitmask.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 76 line(s); detected named item count: 3.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@run-pass; //@ compile-flags: --cfg minisimd_const
- Attributes/features: #![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]; #[path = "../../auxiliary/minisimd.rs"]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
