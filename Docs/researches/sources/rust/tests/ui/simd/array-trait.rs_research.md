# Research: sources/rust/tests/ui/simd/array-trait.rs

## Purpose
`array-trait.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes trait `Simd`, type `Lane`, const `SIZE`, struct `i32x4`, impl `Simd for i32x4`, type `Lane`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 3 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `trait` `Simd` declared as `pub trait Simd {`
- line 10: `type` `Lane` declared as `type Lane: Clone + Copy;`
- line 11: `const` `SIZE` declared as `const SIZE: usize;`
- line 14: `struct` `i32x4` declared as `pub struct i32x4;`
- line 15: `impl` `Simd for i32x4` declared as `impl Simd for i32x4 {`
- line 16: `type` `Lane` declared as `type Lane = i32;`
- line 17: `const` `SIZE` declared as `const SIZE: usize = 4;`
- line 22: `struct` `T` declared as `pub struct T<S: Simd>([S::Lane; S::SIZE]);`
- line 27: `fn` `main` declared as `pub fn main() {`

Directive and attribute surface:
- line 3: `#![allow(dead_code)]`
- line 4: `#![feature(repr_simd, core_intrinsics, generic_const_exprs)]`
- line 5: `#![allow(non_camel_case_types, incomplete_features)]`
- line 20: `#[repr(simd)]`
- line 21: `#[derive(Copy, Clone)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 31: `assert_eq!(3, simd_extract(t, 3));`

## Dependencies
- line 7: `use std::intrinsics::simd::{simd_extract, simd_insert}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/array-trait.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 33 line(s); detected named item count: 9.
- Inline diagnostic expectations: 3 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![allow(dead_code)]; #![feature(repr_simd, core_intrinsics, generic_const_exprs)]; #![allow(non_camel_case_types, incomplete_features)]; #[repr(simd)]; #[derive(Copy, Clone)]
- Representative diagnostics: line 23: `//~^ ERROR unconstrained generic constant` | line 24: `//~| ERROR SIMD vector element type should be a primitive scalar` | line 25: `//~| ERROR unconstrained generic constant`
- Source comments that document intent: line 1: `// Figuring out the size of a vector type that depends on traits doesn't ICE` | line 23: `//~^ ERROR unconstrained generic constant` | line 24: `//~| ERROR SIMD vector element type should be a primitive scalar` | line 25: `//~| ERROR unconstrained generic constant`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
