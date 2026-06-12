# Research: sources/rust/tests/ui/simd/monomorphize-shuffle-index.rs

## Purpose
`monomorphize-shuffle-index.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, fn `simd_shuffle_const_generic`, trait `Shuffle`, const `I`, const `J`, fn `shuffle`. It is driven by //@ revisions: old generic generic_with_fn, //@[old]run-pass, //@[generic_with_fn]run-pass, //@ ignore-backends: gcc, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 16: `mod` `minisimd` declared as `mod minisimd;`
- line 24: `fn` `simd_shuffle_const_generic` declared as `unsafe fn simd_shuffle_const_generic<T, U, const I: &'static [u32]>(a: T, b: T) -> U;`
- line 26: `trait` `Shuffle` declared as `trait Shuffle<const N: usize> {`
- line 27: `const` `I` declared as `const I: Simd<u32, N>;`
- line 28: `const` `J` declared as `const J: &'static [u32] = &Self::I.0;`
- line 30: `fn` `shuffle` declared as `unsafe fn shuffle<T, const M: usize>(&self, a: Simd<T, M>, b: Simd<T, M>) -> Simd<T, N>`
- line 44: `struct` `Thing` declared as `struct Thing<const X: &'static [u32]>;`
- line 46: `fn` `main` declared as `fn main() {`
- line 47: `struct` `I1` declared as `struct I1;`
- line 48: `impl` `Shuffle<4> for I1` declared as `impl Shuffle<4> for I1 {`
- line 49: `const` `I` declared as `const I: Simd<u32, 4> = Simd([0, 2, 4, 6]);`
- line 52: `struct` `I2` declared as `struct I2;`
- line 53: `impl` `Shuffle<2> for I2` declared as `impl Shuffle<2> for I2 {`
- line 54: `const` `I` declared as `const I: Simd<u32, 2> = Simd([1, 5]);`

Directive and attribute surface:
- line 1: `//@ revisions: old generic generic_with_fn`
- line 2: `//@[old]run-pass`
- line 3: `//@[generic_with_fn]run-pass`
- line 4: `//@ ignore-backends: gcc`
- line 5: `#![feature(`
- line 12: `#![cfg_attr(old, feature(core_intrinsics))]`
- line 13: `#![allow(incomplete_features)]`
- line 15: `#[path = "../../auxiliary/minisimd.rs"]`
- line 19: `#[cfg(old)]`
- line 22: `#[cfg(any(generic, generic_with_fn))]`
- line 23: `#[rustc_intrinsic]`
- line 34: `#[cfg(old)]`
- line 36: `#[cfg(generic)]`
- line 39: `#[cfg(generic_with_fn)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 60: `let x: Simd<u8, 4> = I1.shuffle(a, b);`
- line 61: `assert_eq!(x.into_array(), [0, 2, 4, 6]);`
- line 63: `let y: Simd<u8, 2> = I2.shuffle(a, b);`
- line 64: `assert_eq!(y.into_array(), [1, 5]);`

## Dependencies
- line 17: `use minisimd::*`
- line 20: `use std::intrinsics::simd::simd_shuffle`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/monomorphize-shuffle-index.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `Self`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 66 line(s); detected named item count: 14.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@ revisions: old generic generic_with_fn; //@[old]run-pass; //@[generic_with_fn]run-pass; //@ ignore-backends: gcc
- Attributes/features: #![feature(; #![cfg_attr(old, feature(core_intrinsics))]; #![allow(incomplete_features)]; #[path = "../../auxiliary/minisimd.rs"]; #[cfg(old)]; #[cfg(any(generic, generic_with_fn))]; #[rustc_intrinsic]; #[cfg(old)]; #[cfg(generic)]; #[cfg(generic_with_fn)]
- Representative diagnostics: line 38: `//[generic]~^ ERROR overly complex generic constant`
- Source comments that document intent: line 38: `//[generic]~^ ERROR overly complex generic constant`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
