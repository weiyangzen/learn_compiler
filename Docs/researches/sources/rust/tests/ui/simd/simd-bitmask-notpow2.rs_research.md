# Research: sources/rust/tests/ui/simd/simd-bitmask-notpow2.rs

## Purpose
`simd-bitmask-notpow2.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, const `fn`, type `i32x10`, type `i32x20`, fn `main`. It is driven by //@run-pass, //@ ignore-endian-big, //@ ignore-backends: gcc, //@ compile-flags: --cfg minisimd_const, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `mod` `minisimd` declared as `mod minisimd;`
- line 16: `const` `fn` declared as `const fn bitmask() {`
- line 19: `type` `i32x10` declared as `type i32x10 = PackedSimd<i32, 10>;`
- line 47: `type` `i32x20` declared as `type i32x20 = PackedSimd<i32, 20>;`
- line 86: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@run-pass`
- line 4: `//@ ignore-endian-big`
- line 5: `//@ ignore-backends: gcc`
- line 6: `//@ compile-flags: --cfg minisimd_const`
- line 8: `#![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]`
- line 10: `#[path = "../../auxiliary/minisimd.rs"]`
- line 18: `#[allow(non_camel_case_types)]`
- line 46: `#[allow(non_camel_case_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 28: `assert_eq!(bitmask1, mask_bits);`
- line 29: `assert_eq!(bitmask2, mask_bytes);`
- line 41: `assert_eq!(selected1, mask);`
- line 42: `assert_eq!(selected2, mask);`
- line 68: `assert_eq!(bitmask1, mask_bits);`
- line 69: `assert_eq!(bitmask2, mask_bytes);`
- line 81: `assert_eq!(selected1, mask);`
- line 82: `assert_eq!(selected2, mask);`

## Dependencies
- line 12: `use minisimd::*`
- line 14: `use std::intrinsics::simd::{simd_bitmask, simd_select_bitmask}`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/simd-bitmask-notpow2.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 89 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@run-pass; //@ ignore-endian-big; //@ ignore-backends: gcc; //@ compile-flags: --cfg minisimd_const
- Attributes/features: #![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]; #[path = "../../auxiliary/minisimd.rs"]; #[allow(non_camel_case_types)]; #[allow(non_camel_case_types)]
- Source comments that document intent: line 2: `// FIXME: broken codegen on big-endian (https://github.com/rust-lang/rust/issues/127205)` | line 3: `// This should be merged into `simd-bitmask` once that's fixed.` | line 17: `// Non-power-of-2 multi-byte mask.` | line 45: `// Test for a mask where the next multiple of 8 is not a power of two.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
