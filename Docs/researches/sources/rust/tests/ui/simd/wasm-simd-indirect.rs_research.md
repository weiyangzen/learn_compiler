# Research: sources/rust/tests/ui/simd/wasm-simd-indirect.rs

## Purpose
`wasm-simd-indirect.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `main`, mod `a`, fn `api_with_simd_feature`, mod `b`, fn `api_takes_v128`, fn `main`. It is driven by //@ build-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `fn` `main` declared as `fn main() {`
- line 11: `mod` `a` declared as `mod a {`
- line 15: `fn` `api_with_simd_feature` declared as `pub unsafe fn api_with_simd_feature() {`
- line 21: `mod` `b` declared as `mod b {`
- line 25: `fn` `api_takes_v128` declared as `pub fn api_takes_v128(a: v128) -> v128 {`
- line 31: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `//@ build-pass`
- line 3: `#[cfg(target_arch = "wasm32")]`
- line 10: `#[cfg(target_arch = "wasm32")]`
- line 14: `#[target_feature(enable = "simd128")]`
- line 20: `#[cfg(target_arch = "wasm32")]`
- line 24: `#[inline(never)]`
- line 30: `#[cfg(not(target_arch = "wasm32"))]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 12: `use std::arch::wasm32::*`
- line 22: `use std::arch::wasm32::*`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/wasm-simd-indirect.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `target_feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 31 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ build-pass
- Attributes/features: #[cfg(target_arch = "wasm32")]; #[cfg(target_arch = "wasm32")]; #[target_feature(enable = "simd128")]; #[cfg(target_arch = "wasm32")]; #[inline(never)]; #[cfg(not(target_arch = "wasm32"))]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
