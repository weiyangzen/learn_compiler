# Research: sources/rust/tests/ui/simd/intrinsic/inlining-issue67557-ice.rs

## Purpose
`inlining-issue67557-ice.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `Simd2`, struct `SimdShuffleIdx`, fn `main`, fn `inline_me`, const `IDX`. It is driven by //@ run-pass, //@ compile-flags: -Zmir-opt-level=4, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `struct` `Simd2` declared as `struct Simd2([u8; 2]);`
- line 15: `struct` `SimdShuffleIdx` declared as `struct SimdShuffleIdx<const LEN: usize>([u32; LEN]);`
- line 17: `fn` `main` declared as `fn main() {`
- line 24: `fn` `inline_me` declared as `unsafe fn inline_me() -> Simd2 {`
- line 25: `const` `IDX` declared as `const IDX: SimdShuffleIdx<2> = SimdShuffleIdx([0, 3]);`

Directive and attribute surface:
- line 4: `//@ run-pass`
- line 5: `//@ compile-flags: -Zmir-opt-level=4`
- line 6: `#![feature(core_intrinsics, repr_simd)]`
- line 10: `#[repr(simd)]`
- line 11: `#[derive(Debug, PartialEq)]`
- line 14: `#[repr(simd)]`
- line 23: `#[inline(always)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 8: `use std::intrinsics::simd::simd_shuffle`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/inlining-issue67557-ice.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 27 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ compile-flags: -Zmir-opt-level=4
- Attributes/features: #![feature(core_intrinsics, repr_simd)]; #[repr(simd)]; #[derive(Debug, PartialEq)]; #[repr(simd)]; #[inline(always)]
- Source comments that document intent: line 1: `// This used to cause an ICE for an internal index out of range due to simd_shuffle_indices being` | line 2: `// passed the wrong Instance, causing issues with inlining. See #67557.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
