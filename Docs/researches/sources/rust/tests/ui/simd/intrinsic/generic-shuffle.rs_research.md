# Research: sources/rust/tests/ui/simd/intrinsic/generic-shuffle.rs

## Purpose
`generic-shuffle.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `Simd`, fn `main`, const `I`, const `I2`. It is driven by //@ build-fail, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `struct` `Simd` declared as `pub struct Simd<T, const N: usize>([T; N]);`
- line 14: `fn` `main` declared as `fn main() {`
- line 15: `const` `I` declared as `const I: Simd<u32, 2> = Simd([0; 2]);`
- line 16: `const` `I2` declared as `const I2: Simd<f32, 2> = Simd([0.; 2]);`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 6: `#![feature(repr_simd, core_intrinsics)]`
- line 10: `#[repr(simd)]`
- line 11: `#[derive(Copy, Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 8: `use std::intrinsics::simd::simd_shuffle`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-shuffle.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 34 line(s); detected named item count: 4.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: //@ build-fail
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #[repr(simd)]; #[derive(Copy, Clone)]
- Representative diagnostics: line 23: `//~^ ERROR invalid monomorphization of `simd_shuffle` intrinsic` | line 26: `//~^ ERROR invalid monomorphization of `simd_shuffle` intrinsic` | line 29: `//~^ ERROR invalid monomorphization of `simd_shuffle` intrinsic` | line 32: `//~^ ERROR invalid monomorphization of `simd_shuffle` intrinsic`
- Source comments that document intent: line 3: `// Test that the simd_shuffle intrinsic produces ok-ish error` | line 4: `// messages when misused.` | line 23: `//~^ ERROR invalid monomorphization of `simd_shuffle` intrinsic` | line 26: `//~^ ERROR invalid monomorphization of `simd_shuffle` intrinsic`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
