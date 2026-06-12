# Research: sources/rust/tests/ui/simd/intrinsic/float-minmax-pass.rs

## Purpose
`float-minmax-pass.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, const `fn`, fn `main`. It is driven by //@ run-pass, //@ ignore-emscripten, //@ compile-flags: --cfg minisimd_const -O, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `mod` `minisimd` declared as `mod minisimd;`
- line 17: `const` `fn` declared as `const fn minmax() {`
- line 51: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ ignore-emscripten`
- line 3: `//@ compile-flags: --cfg minisimd_const -O`
- line 7: `#![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]`
- line 8: `#![allow(non_camel_case_types)]`
- line 10: `#[path = "../../../auxiliary/minisimd.rs"]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 5: `// Test that the simd_{min,max}imum_number_nsz intrinsics produce the correct results.`
- line 15: `use std::hint::black_box;`
- line 24: `let snan = f32::from_bits(f32::NAN.to_bits() - 1);`
- line 30: `let min1 = simd_minimum_number_nsz(y, black_box(x));`
- line 31: `assert_eq!(min0, min1);`
- line 33: `assert_eq!(min0, e);`
- line 35: `assert_eq!(minn, x);`
- line 36: `let minn = simd_minimum_number_nsz(black_box(y), n);`
- line 37: `assert_eq!(minn, y);`
- line 40: `let max1 = simd_maximum_number_nsz(y, black_box(x));`
- line 41: `assert_eq!(max0, max1);`
- line 43: `assert_eq!(max0, e);`
- line 45: `assert_eq!(maxn, x);`
- line 46: `let maxn = simd_maximum_number_nsz(n, black_box(y));`
- ... 1 additional entries omitted from this compact per-file report

## Dependencies
- line 12: `use minisimd::*`
- line 14: `use std::intrinsics::simd::*`
- line 15: `use std::hint::black_box`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/float-minmax-pass.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 54 line(s); detected named item count: 3.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ ignore-emscripten; //@ compile-flags: --cfg minisimd_const -O
- Attributes/features: #![feature(repr_simd, core_intrinsics, const_trait_impl, const_cmp, const_index)]; #![allow(non_camel_case_types)]; #[path = "../../../auxiliary/minisimd.rs"]
- Source comments that document intent: line 5: `// Test that the simd_{min,max}imum_number_nsz intrinsics produce the correct results.` | line 22: `// The "-1" works because we rely on `NAN` to have an all-0 payload, so the signaling` | line 23: `// bit is the least significant non-zero bit.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
