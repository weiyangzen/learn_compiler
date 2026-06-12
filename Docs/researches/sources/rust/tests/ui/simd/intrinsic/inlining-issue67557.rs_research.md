# Research: sources/rust/tests/ui/simd/intrinsic/inlining-issue67557.rs

## Purpose
`inlining-issue67557.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, type `Simd2`, struct `SimdShuffleIdx`, fn `main`, const `IDX`, fn `assert_10_11`. It is driven by //@ run-pass, //@ compile-flags: -Zmir-opt-level=4, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `mod` `minisimd` declared as `mod minisimd;`
- line 14: `type` `Simd2` declared as `type Simd2 = u8x2;`
- line 17: `struct` `SimdShuffleIdx` declared as `struct SimdShuffleIdx<const LEN: usize>([u32; LEN]);`
- line 19: `fn` `main` declared as `fn main() {`
- line 21: `const` `IDX` declared as `const IDX: SimdShuffleIdx<2> = SimdShuffleIdx([0, 1]);`
- line 35: `fn` `assert_10_11` declared as `fn assert_10_11(x: Simd2) {`
- line 40: `fn` `assert_10_13` declared as `fn assert_10_13(x: Simd2) {`
- line 45: `fn` `inline_me` declared as `unsafe fn inline_me() -> Simd2 {`
- line 46: `const` `IDX` declared as `const IDX: SimdShuffleIdx<2> = SimdShuffleIdx([0, 3]);`

Directive and attribute surface:
- line 4: `//@ run-pass`
- line 5: `//@ compile-flags: -Zmir-opt-level=4`
- line 6: `#![feature(core_intrinsics, repr_simd)]`
- line 8: `#[path = "../../../auxiliary/minisimd.rs"]`
- line 16: `#[repr(simd)]`
- line 34: `#[inline(never)]`
- line 39: `#[inline(never)]`
- line 44: `#[inline(always)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 36: `assert_eq!(x.into_array(), [10, 11]);`
- line 41: `assert_eq!(x.into_array(), [10, 13]);`

## Dependencies
- line 10: `use minisimd::*`
- line 12: `use std::intrinsics::simd::simd_shuffle`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/inlining-issue67557.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 48 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ compile-flags: -Zmir-opt-level=4
- Attributes/features: #![feature(core_intrinsics, repr_simd)]; #[path = "../../../auxiliary/minisimd.rs"]; #[repr(simd)]; #[inline(never)]; #[inline(never)]; #[inline(always)]
- Source comments that document intent: line 1: `// This used to cause assert_10_13 to unexpectingly fail, due to simd_shuffle_indices being passed` | line 2: `// the wrong Instance, causing issues with inlining. See #67557.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
