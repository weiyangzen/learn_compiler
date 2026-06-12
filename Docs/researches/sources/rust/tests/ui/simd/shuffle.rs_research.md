# Research: sources/rust/tests/ui/simd/shuffle.rs

## Purpose
`shuffle.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `Simd`, fn `into_array`, fn `__shuffle_vector16`, fn `main`, const `I1`, const `I2`. It is driven by //@ run-pass, //@ revisions: opt noopt, //@[noopt] compile-flags: -Copt-level=0, //@[opt] compile-flags: -O, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 16: `struct` `Simd` declared as `struct Simd<T, const N: usize>([T; N]);`
- line 18: `fn` `into_array` declared as `fn into_array<T, const N: usize>(v: Simd<T, N>) -> [T; N] {`
- line 23: `fn` `__shuffle_vector16` declared as `unsafe fn __shuffle_vector16<const IDX: Simd<u32, 16>, T, U>(x: T, y: T) -> U {`
- line 27: `fn` `main` declared as `fn main() {`
- line 28: `const` `I1` declared as `const I1: Simd<u32, 4> = Simd([0, 2, 4, 6]);`
- line 29: `const` `I2` declared as `const I2: Simd<u32, 2> = Simd([1, 5]);`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ revisions: opt noopt`
- line 3: `//@[noopt] compile-flags: -Copt-level=0`
- line 4: `//@[opt] compile-flags: -O`
- line 5: `#![feature(repr_simd, core_intrinsics)]`
- line 6: `#![allow(incomplete_features)]`
- line 7: `#![feature(adt_const_params)]`
- line 14: `#[derive(Copy, Clone, ConstParamTy, PartialEq, Eq)]`
- line 15: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 19: `const { assert!(size_of::<Simd<T, N>>() == size_of::<[T; N]>()) }`
- line 34: `assert_eq!(into_array(x), [0, 2, 4, 6]);`
- line 37: `assert_eq!(into_array(y), [1, 5]);`

## Dependencies
- line 9: `use std::marker::ConstParamTy`
- line 11: `use std::intrinsics::simd::simd_shuffle`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/shuffle.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `transmute`, `feature`, `repr(simd)`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 52 line(s); detected named item count: 6.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ revisions: opt noopt; //@[noopt] compile-flags: -Copt-level=0; //@[opt] compile-flags: -O
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(incomplete_features)]; #![feature(adt_const_params)]; #[derive(Copy, Clone, ConstParamTy, PartialEq, Eq)]; #[repr(simd)]
- Source comments that document intent: line 13: `// not using `minisimd` because of the `ConstParamTy`` | line 40: `// Test that an indirection (via an unnamed constant)` | line 41: `// through a const generic parameter also works.` | line 42: `// See https://github.com/rust-lang/rust/issues/113500 for details.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
